Parfait 👍 — tu touches ici à un point essentiel des performances Spring Batch :
le partitionnement (parallel processing) d’un gros fichier pour accélérer son ingestion.

On va voir comment découper proprement un gros CSV et le traiter en parallèle avec des FlatFileItemReader,
sans risque de doublons ni corruption de flux.

⸻

🧩 1️⃣ Objectif

Tu veux qu’un même Job lise un seul gros fichier CSV (ex : clients.csv de plusieurs Go),
et le traite en parallèle via plusieurs workers, chacun lisant une portion du fichier.

Spring Batch fournit ça nativement avec :
	•	un Partitioner (définit les plages de lignes à traiter),
	•	un Step “maître” (partitionne),
	•	un Step “esclave” (lit et insère une portion).

⸻

⚙️ 2️⃣ Structure du job


```
[ masterStep ] → crée les partitions
        ↓
   [ slaveStep ]
        ↓
   +------------+
   | Partition1 | → lit lignes 1–10 000
   | Partition2 | → lit lignes 10 001–20 000
   | Partition3 | → ...
   +------------+
```

Chaque partition aura son propre FlatFileItemReader
avec un offset (startLine) et une limite (endLine).

⸻

✅ 3️⃣ Exemple complet

🔹 1. Le Partitioner

```
@Component
public class FilePartitioner implements Partitioner {

    private static final int LINES_PER_PARTITION = 10000;

    @Override
    public Map<String, ExecutionContext> partition(int gridSize) {
        Map<String, ExecutionContext> partitions = new LinkedHashMap<>();

        try (BufferedReader reader = Files.newBufferedReader(Path.of("/tmp/clients.csv"))) {
            long totalLines = reader.lines().count() - 1; // - header
            long partitionsCount = (totalLines / LINES_PER_PARTITION) + 1;

            for (int i = 0; i < partitionsCount; i++) {
                ExecutionContext ctx = new ExecutionContext();
                ctx.putLong("startLine", i * LINES_PER_PARTITION + 1);
                ctx.putLong("endLine", Math.min((i + 1) * LINES_PER_PARTITION, totalLines));
                partitions.put("partition-" + i, ctx);
            }

        } catch (IOException e) {
            throw new UncheckedIOException(e);
        }

        return partitions;
    }
}
```


⸻

🔹 2. Le FlatFileItemReader configuré dynamiquement

```
@Bean
@StepScope
public FlatFileItemReader<MyItem> csvReader(
        @Value("#{jobParameters['filePath']}") String filePath,
        @Value("#{stepExecutionContext['startLine']}") long startLine,
        @Value("#{stepExecutionContext['endLine']}") long endLine) {

    FlatFileItemReader<MyItem> reader = new FlatFileItemReader<>();
    reader.setResource(new FileSystemResource(filePath));
    reader.setLinesToSkip((int) startLine);
    reader.setMaxItemCount((int) (endLine - startLine + 1));

    DefaultLineMapper<MyItem> mapper = new DefaultLineMapper<>();
    mapper.setLineTokenizer(new DelimitedLineTokenizer());
    mapper.setFieldSetMapper(new BeanWrapperFieldSetMapper<>() {{
        setTargetType(MyItem.class);
    }});
    reader.setLineMapper(mapper);
    return reader;
}

```
🧠 Ici :
	•	startLine → indique la première ligne à lire dans le fichier.
	•	maxItemCount → indique combien de lignes seront traitées dans cette partition.

⸻

🔹 3. Le slaveStep

```
@Bean
public Step slaveStep(JobRepository repo, PlatformTransactionManager txManager,
                      ItemReader<MyItem> reader, ItemWriter<MyItem> writer) {
    return new StepBuilder("slaveStep", repo)
            .<MyItem, MyItem>chunk(1000, txManager)
            .reader(reader)
            .writer(writer)
            .build();
}
```


⸻

🔹 4. Le masterStep

```
@Bean
public Step masterStep(JobRepository repo,
                       PlatformTransactionManager txManager,
                       Step slaveStep,
                       FilePartitioner partitioner,
                       TaskExecutor taskExecutor) {
    return new StepBuilder("masterStep", repo)
            .partitioner("slaveStep", partitioner)
            .step(slaveStep)
            .taskExecutor(taskExecutor)
            .gridSize(4) // nombre de threads
            .build();
}
```


⸻

🔹 5. Le TaskExecutor (threads parallèles)

```
@Bean
public TaskExecutor partitionTaskExecutor() {
    ThreadPoolTaskExecutor exec = new ThreadPoolTaskExecutor();
    exec.setCorePoolSize(4);
    exec.setMaxPoolSize(4);
    exec.setThreadNamePrefix("partition-");
    exec.initialize();
    return exec;
}

```

⸻

🔹 6. Le Job

```
@Bean
public Job importJob(JobRepository repo, Step masterStep) {
    return new JobBuilder("importJob", repo)
            .start(masterStep)
            .build();
}

```

⸻

🧠 4️⃣ Points importants

Élément	Détails
* ✅ Fichier non splitté physiquement	chaque reader lit une plage de lignes
* ✅ @StepScope	obligatoire pour injecter stepExecutionContext
* ⚠️ FlatFileItemReader non thread-safe	1 instance par partition ✔️
* ⚙️ taskExecutor	gère le parallélisme (limité à 4 threads ici)
* 💾 linesToSkip + maxItemCount	contrôle les bornes de lecture


Excellent 👌 — voici la variante “smart partitioner” complète que tu peux copier telle quelle dans ton projet.
Elle gère automatiquement :

* ✅ le header (qu’il ignore proprement)
* ✅ les fichiers dont la taille n’est pas un multiple de ton chunk
* ✅ la création dynamique des partitions équilibrées
* ✅ le parallélisme configurable (threads limités)

⸻

🧩 1️⃣ Le “smart” Partitioner

```
package com.example.batch.partition;

import org.springframework.batch.core.partition.support.Partitioner;
import org.springframework.batch.item.ExecutionContext;

import java.io.BufferedReader;
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.LinkedHashMap;
import java.util.Map;

/**
 * Partitionne automatiquement un gros fichier CSV
 * en plages de lignes équilibrées pour un traitement parallèle.
 *
 * Chaque partition connaît :
 *  - startLine (inclus)
 *  - endLine (inclus)
 */
public class SmartFilePartitioner implements Partitioner {

    private final Path filePath;
    private final int linesPerPartition;

    public SmartFilePartitioner(Path filePath, int linesPerPartition) {
        this.filePath = filePath;
        this.linesPerPartition = linesPerPartition;
    }

    @Override
    public Map<String, ExecutionContext> partition(int gridSize) {
        Map<String, ExecutionContext> partitions = new LinkedHashMap<>();

        long totalLines = countLines(filePath);
        if (totalLines <= 1) {
            throw new IllegalStateException("Fichier vide ou sans données : " + filePath);
        }

        // On ignore la première ligne = header
        long dataLines = totalLines - 1;

        long partitionCount = (long) Math.ceil((double) dataLines / linesPerPartition);

        for (int i = 0; i < partitionCount; i++) {
            long startLine = i * linesPerPartition + 1; // +1 pour le header
            long endLine = Math.min((i + 1) * linesPerPartition, dataLines);

            ExecutionContext ctx = new ExecutionContext();
            ctx.putString("filePath", filePath.toString());
            ctx.putLong("startLine", startLine);
            ctx.putLong("endLine", endLine);
            partitions.put("partition-" + i, ctx);
        }

        return partitions;
    }

    private long countLines(Path file) {
        try (BufferedReader reader = Files.newBufferedReader(file)) {
            return reader.lines().count();
        } catch (IOException e) {
            throw new IllegalStateException("Erreur de lecture du fichier : " + file, e);
        }
    }
}
```


⸻

🧩 2️⃣ Le FlatFileItemReader paramétré par partition

```
@Bean
@StepScope
public FlatFileItemReader<MyItem> csvReader(
        @Value("#{stepExecutionContext['filePath']}") String filePath,
        @Value("#{stepExecutionContext['startLine']}") long startLine,
        @Value("#{stepExecutionContext['endLine']}") long endLine) {

    FlatFileItemReader<MyItem> reader = new FlatFileItemReader<>();
    reader.setResource(new FileSystemResource(filePath));

    // On saute le header + les lignes précédentes à la partition
    reader.setLinesToSkip((int) startLine);

    // On limite la lecture à la plage
    reader.setMaxItemCount((int) (endLine - startLine + 1));

    DefaultLineMapper<MyItem> mapper = new DefaultLineMapper<>();
    mapper.setLineTokenizer(new DelimitedLineTokenizer() {{
        setDelimiter(",");
        setNames("id", "name", "email"); // adapte à ton CSV
    }});
    mapper.setFieldSetMapper(new BeanWrapperFieldSetMapper<>() {{
        setTargetType(MyItem.class);
    }});
    reader.setLineMapper(mapper);

    return reader;
}

```

⸻

🧩 3️⃣ Le Step de traitement (esclave)

```
@Bean
public Step slaveStep(JobRepository repo,
                      PlatformTransactionManager txManager,
                      ItemReader<MyItem> reader,
                      ItemProcessor<MyItem, MyItem> processor,
                      ItemWriter<MyItem> writer) {
    return new StepBuilder("slaveStep", repo)
            .<MyItem, MyItem>chunk(1000, txManager)
            .reader(reader)
            .processor(processor)
            .writer(writer)
            .build();
}
```


⸻

🧩 4️⃣ Le Step maître (partitionné)

```
@Bean
public Step masterStep(JobRepository repo,
                       PlatformTransactionManager txManager,
                       Step slaveStep,
                       TaskExecutor partitionExecutor) {

    Path filePath = Path.of("/tmp/clients.csv");
    SmartFilePartitioner partitioner = new SmartFilePartitioner(filePath, 10_000);

    return new StepBuilder("masterStep", repo)
            .partitioner("slaveStep", partitioner)
            .step(slaveStep)
            .taskExecutor(partitionExecutor)
            .gridSize(4) // 4 threads max
            .build();
}
```


⸻

🧩 5️⃣ Le TaskExecutor (exécution parallèle)

```
@Bean
public TaskExecutor partitionExecutor() {
    ThreadPoolTaskExecutor exec = new ThreadPoolTaskExecutor();
    exec.setCorePoolSize(4);
    exec.setMaxPoolSize(4);
    exec.setQueueCapacity(8);
    exec.setThreadNamePrefix("partition-");
    exec.initialize();
    return exec;
}
```


⸻

🧩 6️⃣ Le Job

```
@Bean
public Job importJob(JobRepository repo, Step masterStep) {
    return new JobBuilder("importJob", repo)
            .start(masterStep)
            .build();
}
```


⸻

🧠 7️⃣ Points clés de ce “Smart Partitioner”

Élément	Détail
* ✅ countLines()	compte les lignes une fois, ignore le header
* ✅ startLine/endLine	bornes précises, sans chevauchement
* ✅ linesToSkip + maxItemCount	contrôle de lecture du Reader
* ✅ Multi-thread	ThreadPoolTaskExecutor gère le parallélisme
* ⚠️ Sécurité	1 FlatFileItemReader par partition (thread-safe)
* 🧩 Adaptable	tu peux injecter dynamiquement le filePath depuis JobParameters


⸻

⚙️ 8️⃣ Si tu veux injecter le chemin du fichier dynamiquement

Tu peux rendre ton partitioner @StepScope :

```
@Bean
@StepScope
public SmartFilePartitioner partitioner(@Value("#{jobParameters['filePath']}") String filePath) {
    return new SmartFilePartitioner(Path.of(filePath), 10_000);
}
```

et adapter ton masterStep :

```
@Bean
public Step masterStep(JobRepository repo,
                       PlatformTransactionManager txManager,
                       Step slaveStep,
                       SmartFilePartitioner partitioner,
                       TaskExecutor partitionExecutor) {
    return new StepBuilder("masterStep", repo)
            .partitioner("slaveStep", partitioner)
            .step(slaveStep)
            .taskExecutor(partitionExecutor)
            .gridSize(4)
            .build();
}
```


