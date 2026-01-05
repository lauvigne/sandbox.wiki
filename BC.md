```
import org.bouncycastle.jce.provider.BouncyCastleProvider;
import org.bouncycastle.openpgp.*;
import org.bouncycastle.openpgp.operator.PBESecretKeyDecryptor;
import org.bouncycastle.openpgp.operator.PublicKeyDataDecryptorFactory;
import org.bouncycastle.openpgp.operator.jcajce.*;

import java.io.*;
import java.nio.file.Files;
import java.nio.file.Path;
import java.security.Security;
import java.util.Iterator;

public final class PgpDecryptor {

    static {
        // Ensure BC provider is registered once.
        if (Security.getProvider(BouncyCastleProvider.PROVIDER_NAME) == null) {
            Security.addProvider(new BouncyCastleProvider());
        }
    }

    /**
     * Decrypt an OpenPGP encrypted file to output.
     * Supports binary/armored, compressed payload, and AEAD (e.g., AES256.OCB) with BC 1.82.
     *
     * @param input          Path to encrypted input (.gpg/.pgp/.asc)
     * @param output         Path to write decrypted bytes
     * @param privateKeyPath Path to secret key file (exported secret key ring), armored or binary
     * @param passphrase     Secret key passphrase (empty string allowed if unprotected)
     */
    public static void decryptFile(Path input, Path output, Path privateKeyPath, String passphrase) throws IOException, PGPException {
        if (passphrase == null) passphrase = "";

        // Load secret keys
        PGPSecretKeyRingCollection secretKeys = loadSecretKeyRingCollection(privateKeyPath);

        // Prepare decryptor for secret key passphrase
        PBESecretKeyDecryptor keyDecryptor = new JcePBESecretKeyDecryptorBuilder()
                .setProvider(BouncyCastleProvider.PROVIDER_NAME)
                .build(passphrase.toCharArray());

        try (InputStream inRaw = Files.newInputStream(input);
             InputStream in = PGPUtil.getDecoderStream(inRaw)) {

            PGPObjectFactory pgpFact = new PGPObjectFactory(in, new JcaKeyFingerprintCalculator());
            Object obj = nextNonMarker(pgpFact);

            // EncryptedDataList might be first or after a PGPMarker
            PGPEncryptedDataList encList;
            if (obj instanceof PGPEncryptedDataList) {
                encList = (PGPEncryptedDataList) obj;
            } else {
                // Sometimes first object is not the encrypted list (rare but possible)
                obj = nextNonMarker(pgpFact);
                if (!(obj instanceof PGPEncryptedDataList)) {
                    throw new PGPException("Input does not contain an encrypted data list (PGPEncryptedDataList). Found: " +
                            (obj == null ? "null" : obj.getClass().getName()));
                }
                encList = (PGPEncryptedDataList) obj;
            }

            // Find matching private key for one of the encrypted session keys
            PGPPrivateKey privateKey = null;
            PGPPublicKeyEncryptedData pbe = null;

            @SuppressWarnings("unchecked")
            Iterator<PGPEncryptedData> it = encList.getEncryptedDataObjects();
            while (it.hasNext() && privateKey == null) {
                PGPEncryptedData ed = it.next();
                if (ed instanceof PGPPublicKeyEncryptedData) {
                    PGPPublicKeyEncryptedData pked = (PGPPublicKeyEncryptedData) ed;
                    privateKey = findPrivateKey(secretKeys, pked.getKeyID(), keyDecryptor);
                    if (privateKey != null) {
                        pbe = pked;
                    }
                }
            }

            if (privateKey == null || pbe == null) {
                throw new PGPException("No suitable private key found to decrypt this message (no matching KeyID in secret keyring).");
            }

            // Build decryptor factory (supports AEAD and classic modes)
            PublicKeyDataDecryptorFactory decryptorFactory =
                    new JcePublicKeyDataDecryptorFactoryBuilder()
                            .setProvider(BouncyCastleProvider.PROVIDER_NAME)
                            .build(privateKey);

            // Decrypt stream
            try (InputStream clear = pbe.getDataStream(decryptorFactory)) {
                byte[] plaintext = extractPayloadBytes(clear);

                // Optional integrity check (MDC/AEAD integrity)
                if (pbe.isIntegrityProtected() && !pbe.verify()) {
                    throw new PGPException("Integrity check failed (MDC/AEAD). The message may be corrupted or tampered.");
                }

                // Write output bytes
                Files.createDirectories(output.toAbsolutePath().getParent());
                Files.write(output, plaintext);
            }
        }
    }

    private static PGPSecretKeyRingCollection loadSecretKeyRingCollection(Path privateKeyPath) throws IOException, PGPException {
        try (InputStream keyInRaw = Files.newInputStream(privateKeyPath);
             InputStream keyIn = PGPUtil.getDecoderStream(keyInRaw)) {
            return new PGPSecretKeyRingCollection(keyIn, new JcaKeyFingerprintCalculator());
        }
    }

    private static PGPPrivateKey findPrivateKey(PGPSecretKeyRingCollection secretKeys, long keyID, PBESecretKeyDecryptor keyDecryptor)
            throws PGPException {
        PGPSecretKey secretKey = secretKeys.getSecretKey(keyID);
        if (secretKey == null) return null;
        return secretKey.extractPrivateKey(new JcePBESecretKeyDecryptorBuilder()
                .setProvider(BouncyCastleProvider.PROVIDER_NAME)
                .build(((JcePBESecretKeyDecryptor) keyDecryptor).getPassPhrase()));
    }

    /**
     * Extract payload from a decrypted PGP stream:
     * - handles compressed data
     * - handles literal data
     * - ignores signatures and returns the literal content (common in signed+encrypted)
     */
    private static byte[] extractPayloadBytes(InputStream clear) throws IOException, PGPException {
        PGPObjectFactory plainFact = new PGPObjectFactory(clear, new JcaKeyFingerprintCalculator());
        Object message = nextNonMarker(plainFact);

        // Unwrap compression if present
        if (message instanceof PGPCompressedData) {
            PGPCompressedData cData = (PGPCompressedData) message;
            try (InputStream compIn = cData.getDataStream()) {
                PGPObjectFactory pgpFact = new PGPObjectFactory(compIn, new JcaKeyFingerprintCalculator());
                message = nextNonMarker(pgpFact);

                // A common structure: one-pass signature -> literal data -> signature list
                if (message instanceof PGPOnePassSignatureList) {
                    message = nextNonMarker(pgpFact);
                }

                if (message instanceof PGPLiteralData) {
                    return readLiteralDataBytes((PGPLiteralData) message);
                }

                // Sometimes it may be nested compressed again
                if (message instanceof PGPCompressedData) {
                    return extractPayloadBytes(((PGPCompressedData) message).getDataStream());
                }

                throw new PGPException("Unsupported PGP message inside compressed data: " +
                        (message == null ? "null" : message.getClass().getName()));
            }
        }

        // Handle signed+encrypted without compression: one-pass signature then literal data
        if (message instanceof PGPOnePassSignatureList) {
            message = nextNonMarker(plainFact);
        }

        if (message instanceof PGPLiteralData) {
            return readLiteralDataBytes((PGPLiteralData) message);
        }

        throw new PGPException("Unsupported PGP message type: " +
                (message == null ? "null" : message.getClass().getName()));
    }

    private static byte[] readLiteralDataBytes(PGPLiteralData ld) throws IOException {
        try (InputStream unc = ld.getInputStream();
             ByteArrayOutputStream out = new ByteArrayOutputStream()) {
            unc.transferTo(out);
            return out.toByteArray();
        }
    }

    private static Object nextNonMarker(PGPObjectFactory factory) throws IOException {
        Object o;
        while ((o = factory.nextObject()) != null) {
            if (!(o instanceof PGPMarker)) return o;
        }
        return null;
    }
}
```