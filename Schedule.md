The log shipping service works by looping through all the databases in parallel (Limited by **MaxThreads**) then waiting a period of time to start the next iteration.  You can control the delay between iterations with **DelayBetweenIterationsMs**.  If a single database has a large volume of log backups to restore it could delay the start of the next iteration.  The **MaxProcessingTimeMins** can be used to control the maximum amount of time to spend processing log restores for a single database.  

```json
  "Config": {
    "PollForNewDatabasesFrequency" : 10,
    "DelayBetweenIterationsMs": 10000,
    "MaxProcessingTimeMins":  60,
    //..
  }
```

If you want more control over when log restores run.  e.g. On the hour, every hour, use the **LogRestoreScheduleCron** instead of **DelayBetweenIterationsMs**.  Also use **PollForNewDatabasesCron** instead of **PollForNewDatabasesFrequency"** if you want to use a cron schedule for new database initialization.

```json
  "Config": {
    "LogRestoreScheduleCron": "0 * * * *",
    "PollForNewDatabasesCron": "0 * * * *",
    //..
  }
```
*This project uses [Cronos](https://github.com/HangfireIO/Cronos) to calculate the next run date from the cron expression.*

## Other

### Timezone Offset

The log shipping service will look for log backups created after the last restored backup.  It's possible that timezone differences could cause issues where we have to process additional log files or it starts processing log files that are too recent.  

```json
  "Config": {
    "OffsetMins": 0,
    //..
  }
```

*Note: If the log files are too recent, the log shipping service with automatically try adjusting the date by 1hr then by 1 day.*  