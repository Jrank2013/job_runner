# Task Scheduler 

A library to handle scheduling and running of various tasks in python. The runner handles the startup and shutdown of the tasks. The scheduler handles the number of concurrent tasks running in the system. It also handles task retries and metrics.

## Scheduler
### Options
```ini
[queue_name]
concurrent_tasks = 1
retries = 3
retry_backoff = 3s
```

### Concurrency
Concurrency is configurable per task. 

## Runner
