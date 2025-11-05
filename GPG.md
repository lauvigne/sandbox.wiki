```
package fr.calitech.test.batch.backend.utils;

import org.bouncycastle.bcpg.ArmoredOutputStream;
import org.bouncycastle.jce.provider.BouncyCastleProvider;
import org.bouncycastle.openpgp.*;
import org.bouncycastle.openpgp.operator.jcajce.*;

import java.io.*;
import java.nio.file.Files;
import java.nio.file.Path;
import java.security.SecureRandom;
import java.security.Security;
import java.util.Date;

import static org.bouncycastle.bcpg.CompressionAlgorithmTags.ZLIB;
import static org.bouncycastle.bcpg.SymmetricKeyAlgorithmTags.AES_256;

public class GpgUtils {
    static {
        Security.addProvider(new BouncyCastleProvider());
    }

    private GpgUtils() {
    }

    /** Chiffre un fichier avec une clé publique */
    public static void encryptFile(Path input, Path output, Path publicKeyPath) throws IOException, PGPException {
        PGPPublicKey publicKey;
        try (InputStream keyIn = PGPUtil.getDecoderStream(Files.newInputStream(publicKeyPath))) {
            PGPPublicKeyRing keyRing = new PGPPublicKeyRing(keyIn, new JcaKeyFingerprintCalculator());
            publicKey = findEncryptionKey(keyRing);
        }

        JcePGPDataEncryptorBuilder encryptorBuilder = new JcePGPDataEncryptorBuilder(AES_256)
                .setWithIntegrityPacket(true)
                .setSecureRandom(new SecureRandom())
                .setProvider("BC");

        PGPEncryptedDataGenerator encryptor = new PGPEncryptedDataGenerator(encryptorBuilder);
        encryptor.addMethod(new JcePublicKeyKeyEncryptionMethodGenerator(publicKey).setProvider("BC"));

        try (OutputStream out = new ArmoredOutputStream(Files.newOutputStream(output));
             OutputStream encryptedOut = encryptor.open(out, new byte[4096])) {

            PGPCompressedDataGenerator compressor = new PGPCompressedDataGenerator(ZLIB);
            try (OutputStream compressedOut = compressor.open(encryptedOut);
                 OutputStream literalOut = new PGPLiteralDataGenerator().open(
                         compressedOut,
                         PGPLiteralData.BINARY,
                         input.getFileName().toString(),
                         Files.size(input),
                         new Date())) {

                Files.copy(input, literalOut);
            }
        }
    }

    /** Déchiffre un fichier avec une clé privée et passphrase */
    public static void decryptFile(Path input, Path output, Path privateKeyPath, String passphrase)
            throws IOException, PGPException {

        try (InputStream encryptedIn = PGPUtil.getDecoderStream(Files.newInputStream(input));
             InputStream keyIn = PGPUtil.getDecoderStream(Files.newInputStream(privateKeyPath))) {

            PGPSecretKey secretKey = findSecretKey(keyIn);
            if (secretKey == null) {
                throw new IllegalArgumentException("Aucune clé secrète valide trouvée");
            }

            PGPPrivateKey privateKey = secretKey.extractPrivateKey(
                    new JcePBESecretKeyDecryptorBuilder().setProvider("BC")
                            .build(passphrase.toCharArray()));

            PGPObjectFactory pgpF = new PGPObjectFactory(encryptedIn, new JcaKeyFingerprintCalculator());
            Object o = pgpF.nextObject();
            PGPEncryptedDataList encList = (o instanceof PGPEncryptedDataList encListO)
                    ? encListO
                    : (PGPEncryptedDataList) pgpF.nextObject();

            PGPPublicKeyEncryptedData encData =
                    (PGPPublicKeyEncryptedData) encList.getEncryptedDataObjects().next();

            try (InputStream clear = encData.getDataStream(
                    new JcePublicKeyDataDecryptorFactoryBuilder()
                            .setProvider("BC")
                            .build(privateKey))) {

                PGPObjectFactory plainFact = new PGPObjectFactory(clear, new JcaKeyFingerprintCalculator());
                Object message = plainFact.nextObject();

                if (message instanceof PGPCompressedData cData) {
                    plainFact = new PGPObjectFactory(cData.getDataStream(), new JcaKeyFingerprintCalculator());
                    message = plainFact.nextObject();
                }

                if (message instanceof PGPLiteralData literal) {
                    try (InputStream unc = literal.getInputStream();
                         OutputStream out = Files.newOutputStream(output)) {
                        unc.transferTo(out);
                    }
                } else {
                    throw new PGPException("Message inattendu : " + message.getClass());
                }

                if (encData.isIntegrityProtected() && !encData.verify()) {
                    throw new PGPException("Échec vérification d'intégrité !");
                }
            }
        }
    }

    // Helpers
    private static PGPPublicKey findEncryptionKey(PGPPublicKeyRing keyRing) {
        for (PGPPublicKey key : keyRing) {
            if (key.isEncryptionKey()) return key;
        }
        throw new IllegalArgumentException("Pas de clé publique d’encryption trouvée");
    }

    private static PGPSecretKey findSecretKey(InputStream keyIn) throws IOException, PGPException {
        PGPSecretKeyRingCollection keys = new PGPSecretKeyRingCollection(keyIn, new JcaKeyFingerprintCalculator());
        for (PGPSecretKeyRing ring : keys) {
            for (PGPSecretKey key : ring) {
                if (key.isSigningKey() || !key.isPrivateKeyEmpty()) {
                    return key;
                }
            }
        }
        return null;
    }
}
```
UT 
```
package fr.calitech.test.batch.backend.utils;

import org.junit.jupiter.api.BeforeAll;
import org.junit.jupiter.api.Test;

import java.nio.file.*;
import java.security.Security;

import static org.assertj.core.api.Assertions.assertThat;

class GpgUtilsTest {
    private static Path privateKeyFile;
    private static Path publicKeyFile;

    @BeforeAll
    static void setupKeys() throws Exception {
        Security.addProvider(new org.bouncycastle.jce.provider.BouncyCastleProvider());

        privateKeyFile = toPath("pgp/private.asc");
        publicKeyFile = toPath("pgp/public.asc");
    }

    private static Path toPath(String resourcePath) throws Exception {
        return Path.of(GpgUtilsTest.class.getClassLoader().getResource(resourcePath).toURI());
    }

    @Test
    void shouldEncryptAndDecryptFile() throws Exception {
        Path plain = Files.createTempFile("plain", ".txt");
        Files.writeString(plain, "content to encrypt !");

        Path encrypted = Files.createTempFile("encrypted", ".gpg");
        Path decrypted = Files.createTempFile("decrypted", ".txt");

        GpgUtils.encryptFile(plain, encrypted, publicKeyFile);
        GpgUtils.decryptFile(encrypted, decrypted, privateKeyFile, "password");

        String content = Files.readString(decrypted);
        assertThat(content).isEqualTo("content to encrypt !");
    }
}

```