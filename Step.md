 
<html>
<head>

</head>
<body>

<p class="p1">Voici un exemple <span class="s1"><b>propre, modulaire et exécutable</b></span> basé sur Spring Boot 3.2+ et Spring Batch 5.</p>
<p class="p2"><span class="s2"><hr></span></p>
<p class="p2"><span class="s2"><h2><b>🧩 Structure générale du Job</b></h2></span></p>


<pre><code>@Configuration
@EnableBatchProcessing
public class CosBatchJobConfig {

    @Bean
    public Job processCosFilesJob(JobRepository jobRepository,
                                  Step downloadStep,
                                  Step decryptStep,
                                  Step decompressStep,
                                  Step processCsvStep) {
        return new JobBuilder(&quot;processCosFilesJob&quot;, jobRepository)
                .start(downloadStep)
                .next(decryptStep)
                .next(decompressStep)
                .next(processCsvStep)
                .build();
    }
}</code></pre>


<p class="p1"><span class="s1"><hr></span></p>
<p class="p1"><span class="s1"><h2><b>🪣 Step 1 – Téléchargement depuis le COS</b></h2></span></p>
<p class="p2"><br></p>
<p class="p3">Tu peux utiliser le SDK S3 compatible COS (par ex. MinIO ou IBM Cloud Object Storage).</p>


<pre><code>@Bean
public Step downloadStep(JobRepository repo, PlatformTransactionManager txManager) {
    return new StepBuilder(&quot;downloadStep&quot;, repo)
            .tasklet((contribution, chunkContext) -&gt; {
                String objectKey = (String) chunkContext.getStepContext().getJobParameters().get(&quot;objectKey&quot;);
                Path localFile = Path.of(&quot;/tmp/&quot;, objectKey);

                // Exemple S3 client
                S3Client s3 = S3Client.builder()
                        .region(Region.EU_WEST_1)
                        .build();

                s3.getObject(GetObjectRequest.builder()
                                .bucket(&quot;my-cos-bucket&quot;)
                                .key(objectKey)
                                .build(),
                        ResponseTransformer.toFile(localFile));

                chunkContext.getStepContext().getStepExecution()
                        .getExecutionContext().put(&quot;downloadedFile&quot;, localFile.toString());

                return RepeatStatus.FINISHED;
            }, txManager)
            .build();
}</code></pre>


<p class="p1"><span class="s1"><hr></span></p>
<p class="p1"><span class="s1"><h2><b>🔐 Step 2 – Déchiffrement GPG</b></h2></span></p>
<p class="p2"><br></p>
<p class="p3"><span class="s2">On peut utiliser </span><span class="s3"><b>BouncyCastle</b></span><span class="s2"> (</span>org.bouncycastle:bcpg-jdk15on<span class="s2">).</span></p>


<pre><code>@Bean
public Step decryptStep(JobRepository repo, PlatformTransactionManager txManager) {
    return new StepBuilder(&quot;decryptStep&quot;, repo)
            .tasklet((contribution, chunkContext) -&gt; {
                String input = (String) chunkContext.getStepContext().getStepExecution()
                        .getExecutionContext().get(&quot;downloadedFile&quot;);
                Path decrypted = Path.of(input + &quot;.dec&quot;);

                GpgUtils.decryptFile(Path.of(input), decrypted, &quot;/secrets/private.key&quot;, &quot;passphrase&quot;);
                chunkContext.getStepContext().getStepExecution()
                        .getExecutionContext().put(&quot;decryptedFile&quot;, decrypted.toString());

                return RepeatStatus.FINISHED;
            }, txManager)
            .build();
}</code></pre>


<p class="p1"><i>(implémentation de </i><span class="s1"><i>GpgUtils</i></span><i> plus bas)</i><i></i></p>
<p class="p2"><span class="s2"><hr></span></p>
<p class="p2"><span class="s2"><h2><b>🗜️ Step 3 – Décompression (ZIP, GZ…)</b></h2></span></p>


<pre><code>@Bean
public Step decompressStep(JobRepository repo, PlatformTransactionManager txManager) {
    return new StepBuilder(&quot;decompressStep&quot;, repo)
            .tasklet((contribution, chunkContext) -&gt; {
                String input = (String) chunkContext.getStepContext().getStepExecution()
                        .getExecutionContext().get(&quot;decryptedFile&quot;);
                Path outputDir = Path.of(&quot;/tmp/unzipped/&quot;);
                Files.createDirectories(outputDir);

                Path uncompressed = ZipUtils.unzip(Path.of(input), outputDir);
                chunkContext.getStepContext().getStepExecution()
                        .getExecutionContext().put(&quot;localCsvFile&quot;, uncompressed.toString());

                return RepeatStatus.FINISHED;
            }, txManager)
            .build();
}</code></pre>


<p class="p1"><span class="s1"><hr></span></p>
<p class="p1"><span class="s1"><h2><b>📄 Step 4 – Lecture du CSV avec<span class="Apple-converted-space"> </span></b></h2><h2><b>FlatFileItemReader</b></h2></span></p>
<p class="p2"><br></p>
<p class="p3"><span class="s2">👉 Ici tu </span><b>récupères le nom du fichier depuis l’ExecutionContext</b><span class="s2">, injecté via </span><span class="s3">StepExecutionListener</span><span class="s2">.</span></p>


<pre><code>@Bean
public Step processCsvStep(JobRepository repo, PlatformTransactionManager txManager,
                           ItemReader&lt;MyRecord&gt; reader, ItemProcessor&lt;MyRecord, MyRecord&gt; processor,
                           ItemWriter&lt;MyRecord&gt; writer) {
    return new StepBuilder(&quot;processCsvStep&quot;, repo)
            .&lt;MyRecord, MyRecord&gt;chunk(100, txManager)
            .reader(reader)
            .processor(processor)
            .writer(writer)
            .listener(new StepExecutionListenerSupport() {
                @Override
                public void beforeStep(StepExecution stepExecution) {
                    String localCsv = stepExecution.getJobExecution()
                            .getExecutionContext().getString(&quot;localCsvFile&quot;);
                    stepExecution.getExecutionContext().put(&quot;localCsvFile&quot;, localCsv);
                }
            })
            .build();
}

@Bean
@StepScope
public FlatFileItemReader&lt;MyRecord&gt; reader(@Value(&quot;#{stepExecutionContext[&#39;localCsvFile&#39;]}&quot;) String localCsv) {
    return new FlatFileItemReaderBuilder&lt;MyRecord&gt;()
            .name(&quot;csvReader&quot;)
            .resource(new FileSystemResource(localCsv))
            .delimited()
            .names(&quot;id&quot;, &quot;name&quot;, &quot;value&quot;)
            .targetType(MyRecord.class)
            .build();
}</code></pre>


<p class="p1"><span class="s1"><hr></span></p>
<p class="p1"><span class="s1"><h2><b>🔧 Exemple utilitaire GPG (simplifié)</b></h2></span></p>


<pre><code>public class GpgUtils {
    public static void decryptFile(Path input, Path output, String privateKeyPath, String passphrase) throws IOException {
        // Exemple simplifié : utilisation du CLI gpg (plus simple qu’un full impl BouncyCastle)
        new ProcessBuilder(&quot;gpg&quot;, &quot;--batch&quot;, &quot;--yes&quot;,
                &quot;--passphrase&quot;, passphrase,
                &quot;--output&quot;, output.toString(),
                &quot;--decrypt&quot;, input.toString())
                .inheritIO()
                .start()
                .waitFor();
    }
}</code></pre>
```
package com.example.batch.util;

import java.io.IOException;
import java.nio.file.*;
import java.util.zip.ZipEntry;
import java.util.zip.ZipInputStream;

public class ZipUtils {

    /**
     * Décompresse un fichier ZIP dans un répertoire cible.
     *
     * @param zipFile    le fichier ZIP à décompresser
     * @param outputDir  le répertoire de sortie (sera créé s'il n'existe pas)
     * @return le Path du premier fichier extrait (utile pour ton batch)
     */
    public static Path unzip(Path zipFile, Path outputDir) throws IOException {
        Files.createDirectories(outputDir);

        Path firstExtracted = null;

        try (ZipInputStream zis = new ZipInputStream(Files.newInputStream(zipFile))) {
            ZipEntry entry;
            while ((entry = zis.getNextEntry()) != null) {
                Path newPath = outputDir.resolve(entry.getName()).normalize();

                if (!newPath.startsWith(outputDir)) {
                    throw new IOException("Tentative de traversal path: " + entry.getName());
                }

                if (entry.isDirectory()) {
                    Files.createDirectories(newPath);
                } else {
                    Files.createDirectories(newPath.getParent());
                    Files.copy(zis, newPath, StandardCopyOption.REPLACE_EXISTING);
                    if (firstExtracted == null) {
                        firstExtracted = newPath;
                    }
                }
                zis.closeEntry();
            }
        }

        return firstExtracted;
    }

public static Path gunzip(Path gzFile, Path outputDir) throws IOException {
    Files.createDirectories(outputDir);
    String fileName = gzFile.getFileName().toString().replaceFirst("\\.gz$", "");
    Path outputFile = outputDir.resolve(fileName);

    try (var gis = new java.util.zip.GZIPInputStream(Files.newInputStream(gzFile))) {
        Files.copy(gis, outputFile, StandardCopyOption.REPLACE_EXISTING);
    }

    return outputFile;
}
}
```

test 
```
package com.example.batch.util;

import org.junit.jupiter.api.*;
import static org.assertj.core.api.Assertions.*;

import java.io.*;
import java.nio.file.*;
import java.util.zip.*;

class ZipUtilsTest {

    private Path tempDir;

    @BeforeEach
    void setUp() throws IOException {
        tempDir = Files.createTempDirectory("ziputil-test-");
    }

    @AfterEach
    void tearDown() throws IOException {
        // Nettoyage récursif
        Files.walk(tempDir)
             .sorted((a, b) -> b.compareTo(a)) // delete children first
             .forEach(path -> {
                 try { Files.deleteIfExists(path); } catch (IOException ignored) {}
             });
    }

    @Test
    void testUnzip_shouldExtractFileCorrectly() throws IOException {
        // given : un zip contenant un fichier test.txt
        Path zipFile = tempDir.resolve("test.zip");
        Path sourceFile = tempDir.resolve("source.txt");
        Files.writeString(sourceFile, "hello zip");

        try (ZipOutputStream zos = new ZipOutputStream(Files.newOutputStream(zipFile))) {
            zos.putNextEntry(new ZipEntry("test.txt"));
            Files.copy(sourceFile, zos);
            zos.closeEntry();
        }

        // when : on décompresse dans /unzipped
        Path outputDir = tempDir.resolve("unzipped");
        Path extracted = ZipUtils.unzip(zipFile, outputDir);

        // then
        assertThat(extracted).exists();
        assertThat(Files.readString(extracted)).isEqualTo("hello zip");
        assertThat(extracted.getFileName().toString()).isEqualTo("test.txt");
    }

    @Test
    void testGunzip_shouldDecompressCorrectly() throws IOException {
        // given : un fichier texte compressé en GZ
        Path gzFile = tempDir.resolve("sample.txt.gz");
        Path sourceFile = tempDir.resolve("sample.txt");
        Files.writeString(sourceFile, "hello gzip");

        try (GZIPOutputStream gos = new GZIPOutputStream(Files.newOutputStream(gzFile))) {
            Files.copy(sourceFile, gos);
        }

        // when : on décompresse avec ZipUtils.gunzip()
        Path outputDir = tempDir.resolve("gunzipped");
        Path result = ZipUtils.gunzip(gzFile, outputDir);

        // then
        assertThat(result).exists();
        assertThat(Files.readString(result)).isEqualTo("hello gzip");
        assertThat(result.getFileName().toString()).isEqualTo("sample.txt");
    }
}
```
<p class="p1"><span class="s1"><hr></span></p>
</body>
</html>