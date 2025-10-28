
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




