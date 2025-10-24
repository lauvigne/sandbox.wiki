```
@Configuration
public class BatchAsyncConfig {

    @Bean
    public ThreadPoolTaskExecutor batchExecutor() {
        ThreadPoolTaskExecutor exec = new ThreadPoolTaskExecutor();
        exec.setCorePoolSize(2);      // nombre de threads simultanés
        exec.setMaxPoolSize(3);       // limite absolue
        exec.setQueueCapacity(10);    // taille de la file d’attente
        exec.setThreadNamePrefix("batch-");
        exec.setWaitForTasksToCompleteOnShutdown(true);
        exec.initialize();
        return exec;
    }

    @Bean
    public JobLauncher asyncJobLauncher(JobRepository jobRepository,
                                        ThreadPoolTaskExecutor batchExecutor) throws Exception {
        SimpleJobLauncher launcher = new SimpleJobLauncher();
        launcher.setJobRepository(jobRepository);
        launcher.setTaskExecutor(batchExecutor);
        launcher.afterPropertiesSet();
        return launcher;
    }
}
```

JobLauncher avec une petite file d’attente interne, parfaitement gérée par Spring.

Les jobs seront exécutés dans l’ordre des requêtes, sans dépassement.

⸻

🧠 Option avancée : rejeter les jobs quand la file est pleine

Si tu veux refuser plutôt que mettre en attente :


exec.setRejectedExecutionHandler(new ThreadPoolExecutor.AbortPolicy());

Cela lancera une exception (TaskRejectedException) si la file est saturée →
tu pourras renvoyer une erreur HTTP 429 (“Too many jobs in progress”) à ton appel REST.

⸻

🧩 Exemple côté contrôleur REST
```
@RestController
@RequestMapping("/api/jobs")
public class JobController {

    private final JobLauncher asyncJobLauncher;
    private final JobRegistry jobRegistry;

    public JobController(JobLauncher asyncJobLauncher, JobRegistry jobRegistry) {
        this.asyncJobLauncher = asyncJobLauncher;
        this.jobRegistry = jobRegistry;
    }

    @PostMapping("/{name}/run")
    public ResponseEntity<String> runJob(@PathVariable String name) {
        try {
            Job job = jobRegistry.getJob(name);
            JobParameters params = new JobParametersBuilder()
                    .addLong("timestamp", System.currentTimeMillis())
                    .toJobParameters();

            asyncJobLauncher.run(job, params);

            return ResponseEntity.accepted()
                    .body("✅ Job '" + name + "' ajouté à la file d’attente");
        } catch (TaskRejectedException e) {
            return ResponseEntity.status(429)
                    .body("🚫 File d’attente pleine, réessaie plus tard");
        } catch (Exception e) {
            return ResponseEntity.internalServerError()
                    .body("❌ Erreur : " + e.getMessage());
        }
    }
}
```

⸻

📊 Suivi et gestion

Tu peux surveiller le pool en live si tu veux ajouter un endpoint d’administration :
```
@GetMapping("/status")
public Map<String, Object> getStatus(@Autowired ThreadPoolTaskExecutor exec) {
    return Map.of(
        "active", exec.getActiveCount(),
        "poolSize", exec.getPoolSize(),
        "queueSize", exec.getThreadPoolExecutor().getQueue().size()
    );
}
```

➡️ Cela te permet de suivre la saturation de la file, utile pour du monitoring ou un dashboard interne.

⸻

🧠 Astuce bonus : ajuster dynamiquement selon les ressources du pod

Tu peux aussi rendre le pool configurable via l’environnement (application.yml) :
```
batch:
  pool:
    core-size: 2
    max-size: 3
    queue-size: 10
```
et dans ton config :
```
@Value("${batch.pool.core-size:2}")
private int coreSize;
```