# Exemple de job_config.json

Ce fichier se trouve dans src/main/resources/job_config.json :
```
{
  "name": "import_clients",
  "filePath": "/data/clients.csv",
  "fileType": "CSV",
  "options": {
    "decompress": true,
    "decrypt": false,
    "aggregate": true
  },
  "headers": ["id", "name", "amount"],
  "provider": "BankX",
  "providerId": "20251022"
}

```

# Classe modèle JobConfig

```
package com.example.batch.config;

import java.util.List;
import java.util.Map;

public class JobConfig {
    private String name;
    private String filePath;
    private String fileType;
    private Map<String, Boolean> options;
    private List<String> headers;
    private String provider;
    private String providerId;

    public String getName() { return name; }
    public String getFilePath() { return filePath; }
    public String getFileType() { return fileType; }
    public Map<String, Boolean> getOptions() { return options; }
    public List<String> getHeaders() { return headers; }
    public String getProvider() { return provider; }
    public String getProviderId() { return providerId; }

    public boolean hasOption(String key) {
        return options != null && Boolean.TRUE.equals(options.get(key));
    }
}

```

#  Classe DynamicJobFactory

```
package com.example.batch.job;

import com.example.batch.config.JobConfig;
import org.springframework.batch.core.Job;
import org.springframework.batch.core.Step;
import org.springframework.batch.core.job.builder.FlowBuilder;
import org.springframework.batch.core.job.builder.JobBuilder;
import org.springframework.batch.core.job.flow.Flow;
import org.springframework.batch.core.repository.JobRepository;
import org.springframework.stereotype.Component;
import org.springframework.transaction.PlatformTransactionManager;

@Component
public class DynamicJobFactory {

    private final JobRepository jobRepository;
    private final PlatformTransactionManager txManager;

    public DynamicJobFactory(JobRepository jobRepository, PlatformTransactionManager txManager) {
        this.jobRepository = jobRepository;
        this.txManager = txManager;
    }

    public Job buildJob(JobConfig config) {
        FlowBuilder<Flow> flowBuilder = new FlowBuilder<>(config.getName() + "_flow");

        Step firstStep = null;
        Step lastStep = null;

        // Step 1 - Décompression
        if (config.hasOption("decompress")) {
            Step decompressStep = new StepBuilder("decompressStep", jobRepository)
                    .tasklet(new SimpleLoggingTasklet("Décompression du fichier " + config.getFilePath()), txManager)
                    .build();
            flowBuilder.start(decompressStep);
            firstStep = decompressStep;
            lastStep = decompressStep;
        }

        // Step 2 - Déchiffrement
        if (config.hasOption("decrypt")) {
            Step decryptStep = new StepBuilder("decryptStep", jobRepository)
                    .tasklet(new SimpleLoggingTasklet("Déchiffrement du fichier"), txManager)
                    .build();
            if (firstStep == null) flowBuilder.start(decryptStep);
            else flowBuilder.next(decryptStep);
            lastStep = decryptStep;
        }

        // Step 3 - Ingestion
        Step loadStep = new StepBuilder("loadStep", jobRepository)
                .tasklet(new SimpleLoggingTasklet("Lecture et insertion du fichier " + config.getFilePath()), txManager)
                .build();
        if (firstStep == null) flowBuilder.start(loadStep);
        else flowBuilder.next(loadStep);
        lastStep = loadStep;

        // Step 4 - Agrégation (optionnelle)
        if (config.hasOption("aggregate")) {
            Step aggregateStep = new StepBuilder("aggregateStep", jobRepository)
                    .tasklet(new SimpleLoggingTasklet("Agrégation des données"), txManager)
                    .build();
            flowBuilder.next(aggregateStep);
            lastStep = aggregateStep;
        }

        // Construction du Flow final
        Flow flow = flowBuilder.end();
        return new JobBuilder(config.getName(), jobRepository)
                .start(flow)
                .end()
                .build();
    }
}

```


# Classe utilitaire : SimpleLoggingTasklet

```
package com.example.batch.job;

import org.springframework.batch.core.StepContribution;
import org.springframework.batch.core.scope.context.ChunkContext;
import org.springframework.batch.core.step.tasklet.Tasklet;
import org.springframework.batch.repeat.RepeatStatus;

public class SimpleLoggingTasklet implements Tasklet {

    private final String message;

    public SimpleLoggingTasklet(String message) {
        this.message = message;
    }

    @Override
    public RepeatStatus execute(StepContribution contribution, ChunkContext chunkContext) {
        System.out.println("▶️ " + message);
        return RepeatStatus.FINISHED;
    }
}

```

#  Exemple d’utilisation

```
package com.example.batch;

import com.example.batch.config.JobConfig;
import com.example.batch.job.DynamicJobFactory;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.springframework.batch.core.Job;
import org.springframework.batch.core.JobParameters;
import org.springframework.batch.core.launch.JobLauncher;
import org.springframework.boot.CommandLineRunner;
import org.springframework.stereotype.Component;

import java.nio.file.Paths;

@Component
public class JobLauncherRunner implements CommandLineRunner {

    private final JobLauncher jobLauncher;
    private final DynamicJobFactory jobFactory;
    private final ObjectMapper mapper = new ObjectMapper();

    public JobLauncherRunner(JobLauncher jobLauncher, DynamicJobFactory jobFactory) {
        this.jobLauncher = jobLauncher;
        this.jobFactory = jobFactory;
    }

    @Override
    public void run(String... args) throws Exception {
        // Charger la configuration JSON depuis un fichier local
        JobConfig config = mapper.readValue(
                Paths.get("src/main/resources/job_config.json").toFile(),
                JobConfig.class
        );

        // Construire dynamiquement le job
        Job job = jobFactory.buildJob(config);

        // Lancer le job
        jobLauncher.run(job, new JobParameters());
    }
}

```