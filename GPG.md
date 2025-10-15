<html>
<head>

</head>
<body>

<p class="p3"><span class="s3"><h3><b>✅ Exemple : déchiffrer un fichier GPG avec BouncyCastle</b></h3></span></p>


<pre><code>
import org.bouncycastle.bcpg.ArmoredOutputStream;
import org.bouncycastle.openpgp.*;
import org.bouncycastle.openpgp.operator.jcajce.*;
import org.bouncycastle.jce.provider.BouncyCastleProvider;

import java.io.*;
import java.nio.file.*;
import java.security.Security;
import java.util.Date;

public class GpgUtils {

    static {
        Security.addProvider(new BouncyCastleProvider());
    }

    public static void encryptFile(Path input, Path output, Path publicKeyPath) throws IOException, PGPException {
        PGPPublicKey publicKey;
        try (InputStream keyIn = PGPUtil.getDecoderStream(Files.newInputStream(publicKeyPath))) {
            PGPPublicKeyRing pubRing = new PGPPublicKeyRing(keyIn, new JcaKeyFingerprintCalculator());
            publicKey = pubRing.getPublicKey();
        }

        // Contenu compressé
        ByteArrayOutputStream literalOut = new ByteArrayOutputStream();
        PGPCompressedDataGenerator compressor = new PGPCompressedDataGenerator(PGPCompressedData.ZIP);
        try (OutputStream compressed = compressor.open(literalOut);
             PGPUtil.CloseableOutputStream literalDataOut =
                     new PGPLiteralDataGenerator().open(compressed, PGPLiteralData.BINARY,
                             input.getFileName().toString(),
                             Files.size(input),
                             new Date())) {
            Files.copy(input, literalDataOut);
        }
        compressor.close();

        // Chiffrement
        try (OutputStream encryptedOut = new ArmoredOutputStream(Files.newOutputStream(output))) {
            PGPEncryptedDataGenerator encryptor =
                    new PGPEncryptedDataGenerator(
                            new JcePublicKeyKeyEncryptionMethodGenerator(publicKey)
                                    .setProvider("BC")
                    );
            try (OutputStream cOut = encryptor.open(encryptedOut, literalOut.toByteArray().length)) {
                cOut.write(literalOut.toByteArray());
            }
        }
    }

    public static void decryptFile(Path input, Path output, Path privateKeyPath, String passphrase)
            throws IOException, PGPException {
        try (InputStream encryptedData = PGPUtil.getDecoderStream(Files.newInputStream(input));
             InputStream keyIn = PGPUtil.getDecoderStream(Files.newInputStream(privateKeyPath))) {

            PGPSecretKey secretKey = findSecretKey(keyIn);
            if (secretKey == null) {
                throw new IllegalArgumentException("Aucune clé privée trouvée dans " + privateKeyPath);
            }

            PGPPrivateKey privateKey = secretKey.extractPrivateKey(
                    new JcePBESecretKeyDecryptorBuilder().setProvider("BC").build(passphrase.toCharArray())
            );

            PGPObjectFactory pgpF = new PGPObjectFactory(encryptedData, new JcaKeyFingerprintCalculator());
            Object o = pgpF.nextObject();
            PGPEncryptedDataList encList = (o instanceof PGPEncryptedDataList)
                    ? (PGPEncryptedDataList) o
                    : (PGPEncryptedDataList) pgpF.nextObject();

            PGPPublicKeyEncryptedData encData = (PGPPublicKeyEncryptedData)
                    encList.getEncryptedDataObjects().next();

            try (InputStream clearData = encData.getDataStream(
                    new JcePublicKeyDataDecryptorFactoryBuilder().setProvider("BC").build(privateKey));
                 OutputStream out = Files.newOutputStream(output)) {

                PGPObjectFactory plainFact = new PGPObjectFactory(clearData, new JcaKeyFingerprintCalculator());
                Object message = plainFact.nextObject();

                if (message instanceof PGPCompressedData compressedData) {
                    plainFact = new PGPObjectFactory(compressedData.getDataStream(), new JcaKeyFingerprintCalculator());
                    message = plainFact.nextObject();
                }

                if (message instanceof PGPLiteralData literalData) {
                    try (InputStream unc = literalData.getInputStream()) {
                        unc.transferTo(out);
                    }
                } else {
                    throw new PGPException("Le message PGP ne contient pas de données littérales.");
                }
            }
        }
    }

    private static PGPSecretKey findSecretKey(InputStream keyIn) throws IOException, PGPException {
        PGPSecretKeyRingCollection keyRings =
                new PGPSecretKeyRingCollection(keyIn, new JcaKeyFingerprintCalculator());
        for (PGPSecretKeyRing keyRing : keyRings) {
            for (PGPSecretKey key : keyRing) {
                if (key.isSigningKey() || !key.isPrivateKeyEmpty()) {
                    return key;
                }
            }
        }
        return null;
    }
}
</code></pre>
UT 
<pre><code>
import org.bouncycastle.bcpg.ArmoredOutputStream;
import org.bouncycastle.openpgp.*;
import org.bouncycastle.openpgp.operator.jcajce.*;
import org.junit.jupiter.api.BeforeAll;
import org.junit.jupiter.api.Test;

import java.io.*;
import java.nio.file.*;
import java.security.*;
import java.util.Date;

import static org.assertj.core.api.Assertions.assertThat;

class GpgUtilsTest {

    private static Path privateKeyFile;
    private static Path publicKeyFile;

    @BeforeAll
    static void setupKeys() throws Exception {
        Security.addProvider(new org.bouncycastle.jce.provider.BouncyCastleProvider());

        // Génère une paire de clés RSA temporaire
        KeyPairGenerator kpg = KeyPairGenerator.getInstance("RSA", "BC");
        kpg.initialize(2048);
        KeyPair kp = kpg.generateKeyPair();

        // Crée une clé secrète et publique PGP
        PGPKeyPair pgpKp = new JcaPGPKeyPair(PGPPublicKey.RSA_GENERAL, kp, new Date());
        PGPSecretKey secretKey = new PGPSecretKey(
                PGPSignature.DEFAULT_CERTIFICATION,
                pgpKp,
                "test@example.com",
                null, null, null,
                new JcaPGPContentSignerBuilder(pgpKp.getPublicKey().getAlgorithm(), PGPUtil.SHA256).setProvider("BC"),
                new JcePBESecretKeyEncryptorBuilder(PGPEncryptedData.AES_256, new JcaPGPDigestCalculatorProviderBuilder().build())
                        .setProvider("BC")
                        .build("password".toCharArray())
        );
        PGPPublicKey publicKey = secretKey.getPublicKey();

        // Écrit les clés dans des fichiers temporaires ASCII armor
        privateKeyFile = Files.createTempFile("private", ".asc");
        publicKeyFile = Files.createTempFile("public", ".asc");

        try (ArmoredOutputStream out = new ArmoredOutputStream(Files.newOutputStream(privateKeyFile))) {
            secretKey.encode(out);
        }
        try (ArmoredOutputStream out = new ArmoredOutputStream(Files.newOutputStream(publicKeyFile))) {
            publicKey.encode(out);
        }
    }

    @Test
    void shouldDecryptEncryptedFile() throws Exception {
        // 🔹 Fichier à chiffrer
        Path plainFile = Files.createTempFile("plain", ".txt");
        Files.writeString(plainFile, "Bonjour BouncyCastle!");

        // 🔹 Fichier chiffré + fichier déchiffré
        Path encryptedFile = Files.createTempFile("encrypted", ".gpg");
        Path decryptedFile = Files.createTempFile("decrypted", ".txt");

        // 🔹 Chiffrement (simple helper ci-dessous)
        GpgUtils.encryptFile(plainFile, encryptedFile, publicKeyFile);

        // 🔹 Déchiffrement avec ton utilitaire
        GpgUtils.decryptFile(encryptedFile, decryptedFile, privateKeyFile, "password");

        // ✅ Vérifie le résultat
        String result = Files.readString(decryptedFile);
        assertThat(result).isEqualTo("Bonjour BouncyCastle!");
    }
}
</code></pre>

<p class="p1"><span class="s1"><hr></span></p>
<p class="p1"><span class="s1"><h3><b>⚙️ Maven dependency</b></h3></span></p>


<pre><code>&lt;dependency&gt;
  &lt;groupId&gt;org.bouncycastle&lt;/groupId&gt;
  &lt;artifactId&gt;bcprov-jdk18on&lt;/artifactId&gt;
  &lt;version&gt;1.78&lt;/version&gt;
&lt;/dependency&gt;
&lt;dependency&gt;
  &lt;groupId&gt;org.bouncycastle&lt;/groupId&gt;
  &lt;artifactId&gt;bcpg-jdk18on&lt;/artifactId&gt;
  &lt;version&gt;1.78&lt;/version&gt;
&lt;/dependency&gt;</code></pre>


</body>
</html>