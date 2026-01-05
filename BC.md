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
        if (Security.getProvider(BouncyCastleProvider.PROVIDER_NAME) == null) {
            Security.addProvider(new BouncyCastleProvider());
        }
    }

    public static void decryptFile(Path input,
                                   Path output,
                                   Path privateKeyPath,
                                   String passphrase) throws IOException, PGPException {
        if (passphrase == null) passphrase = "";
        char[] pass = passphrase.toCharArray();

        PGPSecretKeyRingCollection secretKeys = loadSecretKeyRingCollection(privateKeyPath);

        try (InputStream inRaw = Files.newInputStream(input);
             InputStream in = PGPUtil.getDecoderStream(inRaw)) {

            PGPObjectFactory pgpFact = new PGPObjectFactory(in, new JcaKeyFingerprintCalculator());
            Object obj = nextNonMarker(pgpFact);

            PGPEncryptedDataList encList;
            if (obj instanceof PGPEncryptedDataList) {
                encList = (PGPEncryptedDataList) obj;
            } else {
                obj = nextNonMarker(pgpFact);
                if (!(obj instanceof PGPEncryptedDataList)) {
                    throw new PGPException("No PGPEncryptedDataList found in input.");
                }
                encList = (PGPEncryptedDataList) obj;
            }

            // Find matching private key for any recipient in the file
            PGPPrivateKey privateKey = null;
            PGPPublicKeyEncryptedData pkEncData = null;

            @SuppressWarnings("unchecked")
            Iterator<PGPEncryptedData> it = encList.getEncryptedDataObjects();
            while (it.hasNext() && privateKey == null) {
                PGPEncryptedData ed = it.next();
                if (ed instanceof PGPPublicKeyEncryptedData) {
                    PGPPublicKeyEncryptedData pked = (PGPPublicKeyEncryptedData) ed;
                    privateKey = findPrivateKey(secretKeys, pked.getKeyID(), pass);
                    if (privateKey != null) {
                        pkEncData = pked;
                    }
                }
            }

            if (privateKey == null || pkEncData == null) {
                throw new PGPException("No suitable private key found for this message (no matching KeyID).");
            }

            PublicKeyDataDecryptorFactory decryptorFactory =
                    new JcePublicKeyDataDecryptorFactoryBuilder()
                            .setProvider(BouncyCastleProvider.PROVIDER_NAME)
                            .build(privateKey);

            try (InputStream clear = pkEncData.getDataStream(decryptorFactory)) {
                byte[] plaintext = extractPayloadBytes(clear);

                // Integrity check (works for MDC and AEAD when supported)
                if (pkEncData.isIntegrityProtected() && !pkEncData.verify()) {
                    throw new PGPException("Integrity check failed (message corrupted or tampered).");
                }

                Path parent = output.toAbsolutePath().getParent();
                if (parent != null) Files.createDirectories(parent);
                Files.write(output, plaintext);
            }
        }
    }

    private static PGPSecretKeyRingCollection loadSecretKeyRingCollection(Path privateKeyPath)
            throws IOException, PGPException {
        try (InputStream keyInRaw = Files.newInputStream(privateKeyPath);
             InputStream keyIn = PGPUtil.getDecoderStream(keyInRaw)) {
            return new PGPSecretKeyRingCollection(keyIn, new JcaKeyFingerprintCalculator());
        }
    }

    private static PGPPrivateKey findPrivateKey(PGPSecretKeyRingCollection secretKeys,
                                           KeyIdentifier keyIdentifier,
                                           char[] passphrase) throws PGPException {

    PBESecretKeyDecryptor decryptor =
            new JcePBESecretKeyDecryptorBuilder()
                    .setProvider("BC")
                    .build(passphrase);

    // 1️⃣ Lookup direct via KeyIdentifier (le plus efficace)
    PGPSecretKey secretKey = secretKeys.getSecretKey(keyIdentifier);
    if (secretKey != null) {
        return secretKey.extractPrivateKey(decryptor);
    }

    // 2️⃣ Fallback : scan complet (utile si keyring exotique / sous-clés)
    @SuppressWarnings("unchecked")
    Iterator<PGPSecretKeyRing> rings = secretKeys.getKeyRings();
    while (rings.hasNext()) {
        PGPSecretKeyRing ring = rings.next();

        @SuppressWarnings("unchecked")
        Iterator<PGPSecretKey> keys = ring.getSecretKeys();
        while (keys.hasNext()) {
            PGPSecretKey k = keys.next();

            if (k.getKeyIdentifier().equals(keyIdentifier)) {
                return k.extractPrivateKey(decryptor);
            }
        }
    }

    return null; // aucune clé correspondante
}

    private static byte[] extractPayloadBytes(InputStream clear) throws IOException, PGPException {
        PGPObjectFactory plainFact = new PGPObjectFactory(clear, new JcaKeyFingerprintCalculator());
        Object message = nextNonMarker(plainFact);

        if (message instanceof PGPCompressedData) {
            PGPCompressedData cData = (PGPCompressedData) message;
            try (InputStream compIn = cData.getDataStream()) {
                return extractPayloadBytes(compIn);
            }
        }

        // Signed+encrypted often: OnePassSignatureList then LiteralData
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