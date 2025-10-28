# Étape 1 — définir une petite interface d’adaptation
```
public interface DatabaseAdapter {
    Object adaptJson(Object value);
}
```


PostgreSQL

```
@Profile("local")
@Component
public class PostgresDatabaseAdapter implements DatabaseAdapter {

    private static final ObjectMapper mapper = new ObjectMapper();

    @Override
    public Object adaptJson(Object value) {
        try {
            org.postgresql.util.PGobject pg = new org.postgresql.util.PGobject();
            pg.setType("jsonb");
            pg.setValue(mapper.writeValueAsString(value));
            return pg;
        } catch (Exception e) {
            throw new RuntimeException(e);
        }
    }
}
```

H2 (ou autre base de test)

```
@Profile("test")
@Component
public class H2DatabaseAdapter implements DatabaseAdapter {

    private static final ObjectMapper mapper = new ObjectMapper();

    @Override
    public Object adaptJson(Object value) {
        try {
            return mapper.writeValueAsString(value);
        } catch (Exception e) {
            throw new RuntimeException(e);
        }
    }
}

```

⸻

Tu peux créer ton JdbcBatchItemWriter via un factory Spring qui injecte automatiquement l’adaptateur du profil actif :

```
@Component
public class FragmentWriterFactory {

    private final DataSource dataSource;
    private final DatabaseAdapter dbAdapter;

    public FragmentWriterFactory(DataSource dataSource, DatabaseAdapter dbAdapter) {
        this.dataSource = dataSource;
        this.dbAdapter = dbAdapter;
    }

    public JdbcBatchItemWriter<DataSasFragment> createWriter() {
        return new JdbcBatchItemWriterBuilder<DataSasFragment>()
            .dataSource(dataSource)
            .sql("""
                INSERT INTO data_sas_fragment (batch_execution_id, business_key, source, fragment)
                VALUES (:batchExecutionId, :businessKey, :source, :fragment)
                ON CONFLICT (batch_execution_id, business_key, source)
                DO UPDATE SET fragment = EXCLUDED.fragment, updated_at = now()
                """)
            .itemPreparedStatementSetter((item, ps) -> {
                ps.setLong(1, item.batchExecutionId());
                ps.setString(2, item.businessKey());
                ps.setString(3, item.source());
                ps.setObject(4, dbAdapter.adaptJson(item.fragment())); // 💡 conversion dynamique ici
            })
            .build();
    }
}

```

Et dans ta configuration Batch :

```
@Bean
public Step importStep(JobRepository repo, PlatformTransactionManager tx, FragmentWriterFactory writerFactory, ItemReader<DataSasFragment> reader) {
    return new StepBuilder("import-step", repo)
        .<DataSasFragment, DataSasFragment>chunk(1000, tx)
        .reader(reader)
        .writer(writerFactory.createWriter())
        .build();
}
```	
 

si tu veux l’utiliser dans plusieurs jobs

Tu peux aussi exposer l’adaptateur via un simple bean :

```
@Bean
public ItemPreparedStatementSetter<DataSasFragment> fragmentSetter(DatabaseAdapter dbAdapter) {
    return (item, ps) -> {
        ps.setLong(1, item.batchExecutionId());
        ps.setString(2, item.businessKey());
        ps.setString(3, item.source());
        ps.setObject(4, dbAdapter.adaptJson(item.fragment()));
    };
}
```
