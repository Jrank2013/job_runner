# Job Runner

A library to handle scheduling and running of various jobs in python. The runner handles the startup and shutdown of the jobs. The scheduler handles the number of concurrent jobs running in the system. It also handles job retries and metrics.

## Scheduler
### Options
```ini
[queue_name]
concurrent_jobs = 1
retries = 3
retry_backoff = 3s
```

### Concurrency
Concurrency is configurable per job. 

## Runner