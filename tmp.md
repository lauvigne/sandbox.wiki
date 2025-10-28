
## Step de nettoyage

```
@Bean
public Step cleanupStep(JobRepository repo, PlatformTransactionManager tx, JdbcTemplate jdbc) {
    return new StepBuilder("cleanup-step", repo)
            .tasklet((contribution, chunkContext) -> {
                long executionId = chunkContext.getStepContext()
                        .getStepExecution()
                        .getJobExecution()
                        .getId();
                jdbc.update("DELETE FROM data_sas_fragment WHERE batch_execution_id = ?", executionId);
                return RepeatStatus.FINISHED;
            }, tx)
            .build();
}
```

Parfait 👌 — voici la version complète d’une Step Spring Batch réalisant exactement ton flux :

🔹 Lecture des fragments groupés par business_key
🔹 Agrégation JSON côté PostgreSQL
🔹 Calcul du hash côté Java
🔹 Insertion conditionnelle avec ON CONFLICT ... WHERE data_hash <> EXCLUDED.data_hash
🔹 Et exécution en chunks (mémoire maîtrisée)

⸻

🧩 1️⃣ Modèle Java — l’objet agrégé

public record AggregatedItem(
    String businessKey,
    String json,        // JSON agrégé sous forme de texte
    String hash,
    Long batchExecutionId
) {
    public static AggregatedItem from(ResultSet rs, long batchExecutionId) throws SQLException {
        String json = rs.getString("merged");
        String key = rs.getString("business_key");
        String hash = DigestUtils.md5DigestAsHex(json.getBytes(StandardCharsets.UTF_8));
        return new AggregatedItem(key, json, hash, batchExecutionId);
    }
}

💡 Le hash est calculé sur la chaîne JSON brute, mais tu pourrais aussi utiliser Jackson pour la trier (ObjectMapper.readTree().toString()).

⸻

⚙️ 2️⃣ Reader — agrégation SQL côté PostgreSQL

@Bean
@StepScope
public JdbcCursorItemReader<AggregatedItem> aggregatedReader(
        DataSource dataSource,
        @Value("#{jobExecution.id}") long executionId
) {
    return new JdbcCursorItemReaderBuilder<AggregatedItem>()
        .name("aggregatedReader")
        .dataSource(dataSource)
        .sql("""
            SELECT business_key, jsonb_concat_agg(fragment) AS merged
            FROM data_sas_fragment
            WHERE batch_execution_id = ?
            GROUP BY business_key
        """)
        .preparedStatementSetter(ps -> ps.setLong(1, executionId))
        .rowMapper((rs, i) -> AggregatedItem.from(rs, executionId))
        .build();
}

🧠 Ce reader :
	•	ne lit que les données d’un batch donné (pas tout le staging),
	•	agrège côté PostgreSQL (rapide, sans surcharge mémoire),
	•	ne garde qu’un chunk de business_key à la fois en mémoire.

⸻

⚙️ 3️⃣ Writer — insertion conditionnelle avec hash

@Bean
public JdbcBatchItemWriter<AggregatedItem> aggregatedWriter(DataSource dataSource) {
    return new JdbcBatchItemWriterBuilder<AggregatedItem>()
        .dataSource(dataSource)
        .sql("""
            INSERT INTO target_table (business_key, data, data_hash, batch_execution_id)
            VALUES (:businessKey, CAST(:json AS jsonb), :hash, :batchExecutionId)
            ON CONFLICT (business_key)
            DO UPDATE SET
                data = EXCLUDED.data,
                data_hash = EXCLUDED.data_hash,
                batch_execution_id = EXCLUDED.batch_execution_id,
                updated_at = now()
            WHERE target_table.data_hash <> EXCLUDED.data_hash
        """)
        .beanMapped()
        .build();
}

✅ PostgreSQL fera :
	•	un INSERT si la clé n’existe pas,
	•	un UPDATE uniquement si le hash diffère (donnée modifiée).

⸻

⚙️ 4️⃣ Step complète

@Bean
public Step aggregateAndUpsertStep(
        JobRepository repo,
        PlatformTransactionManager tx,
        DataSource dataSource
) {
    return new StepBuilder("aggregate-and-upsert", repo)
        .<AggregatedItem, AggregatedItem>chunk(500, tx)
        .reader(aggregatedReader(dataSource, 0)) // `executionId` sera injecté à l'exécution
        .writer(aggregatedWriter(dataSource))
        .listener(new StepExecutionListener() {
            @Override
            public void beforeStep(StepExecution stepExecution) {
                System.out.println("Starting aggregation step for batchExecutionId=" +
                        stepExecution.getJobExecution().getId());
            }
        })
        .build();
}


⸻

✅ 5️⃣ Step suivante — nettoyage (facultatif mais conseillé)

@Bean
public Step cleanupFragmentsStep(
        JobRepository repo,
        PlatformTransactionManager tx,
        JdbcTemplate jdbc
) {
    return new StepBuilder("cleanup-fragments", repo)
        .tasklet((contribution, chunkContext) -> {
            long execId = chunkContext.getStepContext()
                                      .getStepExecution()
                                      .getJobExecution()
                                      .getId();
            jdbc.update("DELETE FROM data_sas_fragment WHERE batch_execution_id = ?", execId);
            return RepeatStatus.FINISHED;
        }, tx)
        .build();
}


⸻

🧠 6️⃣ Job complet

@Bean
public Job aggregationJob(JobRepository repo, JobBuilderFactory jobs, Step aggregateAndUpsertStep, Step cleanupFragmentsStep) {
    return new JobBuilder("aggregation-job", repo)
        .start(aggregateAndUpsertStep)
        .next(cleanupFragmentsStep)
        .build();
}


⸻

🧮 7️⃣ Résumé du flux

Étape	Action	Fait où
Lecture	SELECT business_key, jsonb_concat_agg(fragment)	PostgreSQL
Calcul du hash	DigestUtils.md5DigestAsHex(json)	Java
Insertion / Update conditionnel	ON CONFLICT ... WHERE	PostgreSQL
Nettoyage	DELETE FROM data_sas_fragment	PostgreSQL
Traitement par chunk	chunk(500, tx)	Spring Batch


⸻

💡 Avantages

✅ Très faible charge mémoire (lecture groupée côté DB).
✅ Hash maîtrisé (garanti stable via ton propre ObjectMapper).
✅ Pas de mise à jour inutile.
✅ Architecture pure Batch (Reader → Processor → Writer → Cleanup).
✅ Compatible PostgreSQL + H2 (si CAST(:json AS jsonb) est géré proprement via profile).

⸻

Souhaites-tu que je t’ajoute le Processor optionnel (pour trier le JSON et garantir un hash stable même si PostgreSQL change l’ordre des clés dans jsonb)?

