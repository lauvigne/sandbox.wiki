## Architecture du batch

Étape par étape :
	1.	Step(s) d’import CSV
	•	Chaque fichier CSV est lu via un FlatFileItemReader.
	•	Chaque ligne est transformée en Map<String,String> (ou record métier).
	•	Chaque Step insère ses lignes dans la table data_sas_fragment,
avec les colonnes :
batch_execution_id, business_key, source, fragment.
	2.	Step d’agrégation
	•	Agrège toutes les lignes d’un même business_key d’un même batch_execution_id.
	•	Fusionne les fragments JSON avec jsonb_concat_agg(fragment).
	•	Insère le résultat dans target_table.
	3.	Step de nettoyage
	•	Supprime les fragments de data_sas_fragment du batch_execution_id courant.

⸻

## Tables SQL

Table de staging (temporaire)
```
CREATE TABLE data_sas_fragment (
  batch_execution_id BIGINT NOT NULL,       -- ID de l'exécution Spring Batch
  business_key       TEXT   NOT NULL,
  source             TEXT   NOT NULL,
  fragment           JSONB  NOT NULL,
  updated_at         TIMESTAMPTZ NOT NULL DEFAULT now(),
  PRIMARY KEY (batch_execution_id, business_key, source)
);
```

Table finale (agrégée)

```
CREATE TABLE target_table (
  business_key TEXT PRIMARY KEY,
  data         JSONB NOT NULL,
  batch_execution_id BIGINT NOT NULL,
  inserted_at TIMESTAMPTZ DEFAULT now()
);
```


⸻

⚙️ 3️⃣ Fonctions SQL à livrer dans Flyway

Crée un script V1__jsonb_concat_agg.sql dans src/main/resources/db/migration/ :

```
-- Fonction simple de concaténation JSONB (wrapper pour ||)
CREATE OR REPLACE FUNCTION jsonb_concat(a jsonb, b jsonb)
RETURNS jsonb LANGUAGE sql IMMUTABLE AS
$$
  SELECT coalesce(a, '{}'::jsonb) || coalesce(b, '{}'::jsonb)
$$;

-- Agrégat basé sur cette fonction
CREATE AGGREGATE IF NOT EXISTS jsonb_concat_agg(jsonb)
(
  sfunc = jsonb_concat,
  stype = jsonb,
  initcond = '{}'
);
```


⸻

## Step Spring Batch (import CSV)


```
@Bean
public Step importFileStep(
        JobRepository repo,
        PlatformTransactionManager tx,
        DataSource dataSource,
        @Value("#{jobParameters['sourceName']}") String sourceName
) {
    return new StepBuilder("import-" + sourceName, repo)
            .<MyCsvRow, Map<String,Object>>chunk(1000, tx)
            .reader(csvReader(sourceName))
            .processor(item -> {
                Map<String,Object> params = new HashMap<>();
                params.put("batch_execution_id", null); // sera défini au moment de l'insertion
                params.put("business_key", item.getBusinessKey());
                params.put("source", sourceName);
                params.put("fragment", JsonbUtils.toJsonb(item.getFragment()));
                return params;
            })
            .writer(new JdbcBatchItemWriterBuilder<Map<String,Object>>()
                    .dataSource(dataSource)
                    .sql("""
                        INSERT INTO data_sas_fragment (batch_execution_id, business_key, source, fragment)
                        VALUES (:batch_execution_id, :business_key, :source, :fragment)
                        ON CONFLICT (batch_execution_id, business_key, source)
                        DO UPDATE SET fragment = EXCLUDED.fragment, updated_at = now()
                        """)
                    .itemSqlParameterSourceProvider(new MapSqlParameterSourceProvider())
                    .build())
            .listener(new StepExecutionListener() {
                @Override
                public void beforeStep(StepExecution stepExecution) {
                    long executionId = stepExecution.getJobExecution().getId();
                    stepExecution.getExecutionContext().put("executionId", executionId);
                }

                @Override
                public ExitStatus afterStep(StepExecution stepExecution) {
                    return ExitStatus.COMPLETED;
                }
            })
            .build();
}

```
➡️ Tu peux injecter executionId dans ton processor pour remplir batch_execution_id.

⸻

##  Step d’agrégation

```
@Bean
public Step aggregateStep(JobRepository repo, PlatformTransactionManager tx, JdbcTemplate jdbc) {
    return new StepBuilder("aggregate-step", repo)
            .tasklet((contribution, chunkContext) -> {

                long executionId = chunkContext.getStepContext()
                        .getStepExecution()
                        .getJobExecution()
                        .getId();

                String sql = """
                    INSERT INTO target_table (business_key, data, batch_execution_id)
                    SELECT business_key,
                           jsonb_concat_agg(fragment) AS data,
                           ?
                    FROM data_sas_fragment
                    WHERE batch_execution_id = ?
                    GROUP BY business_key
                    """;

                jdbc.update(sql, executionId, executionId);
                return RepeatStatus.FINISHED;
            }, tx)
            .build();
}

```

⸻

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




⸻

📦 8️⃣ Utilitaire JsonbUtils

Pour centraliser la conversion Map → PGobject (et compatibilité H2) :

```
public final class JsonbUtils {
    private static final ObjectMapper mapper = new ObjectMapper();

    private JsonbUtils() {}

    public static Object toJsonb(Object value) {
        try {
            if (isPostgres()) {
                org.postgresql.util.PGobject pg = new org.postgresql.util.PGobject();
                pg.setType("jsonb");
                pg.setValue(mapper.writeValueAsString(value));
                return pg;
            } else {
                return mapper.writeValueAsString(value);
            }
        } catch (Exception e) {
            throw new RuntimeException(e);
        }
    }

    private static boolean isPostgres() {
        return System.getProperty("spring.datasource.url", "").contains("postgres");
    }
}
```