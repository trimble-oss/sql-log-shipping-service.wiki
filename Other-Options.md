### Timezone Offset

The log shipping service will look for log backups created after the last restored backup.  It's possible that timezone differences could cause issues where we have to process additional log files or it starts processing log files that are too recent.  

`LogShippingService.exe --OffsetMins 0`


```json
  "Config": {
    "OffsetMins": 0,
```

### Header verification

Header verification is done by default using RESTORE HEADERONLY to validate the backup before running RESTORE LOG.  This adds some extra overhead.  It's possible to turn off header verification using:

`LogShippingService.exe --CheckHeaders false`

```json
  "Config": {
    "CheckHeaders": false,
```

### Restore Delay

Introduce a delay to the restore process to guarantee a set amount of time is available to recover from application/user errors.  This allows us to restore to a point in time before the error occurred without needing to start the restore from scratch.

`LogShippingService.exe --RestoreDelayMins 60`

```json
  "Config": {
    "RestoreDelayMins": 60,
```

### STOPAT

Use the StopAt configuration option to do a point in time restore to the specified time.

`LogShippingService.exe --StopAt "2024-03-27 13:56:01"`

```json
  "Config": {
    "StopAt": "2024-03-27 13:56:01",
```