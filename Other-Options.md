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

### RestoreDatabaseNamePrefix

This option can be used if you want to restore a copy of your databases with a different name.  This option adds a prefix to the name. e.g.

`LogShippingService --RestoreDatabaseNamePrefix "CopyOf_"`

A database called *DB1* will be named *CopyOf_DB1*

### RestoreDatabaseNameSuffix

This option can be used if you want to restore a copy of your databases with a different name.  This option adds a suffix to the name. e.g.

`LogShippingService --RestoreDatabaseNameSuffix "_Copy"`

A database called *DB1* will be named *DB1_Copy*

### OldName / NewName

This option can be used if you want to restore a copy of your databases with a different name.  You can explicitly map the old name to the new name. Repeat as needed for each database.  e.g.

`LogShippingService --OldName "DB1" --NewName "Database1"`

`LogShippingService --OldName "DB2" --NewName "Database2"`

`LogShippingService --OldName "DB3" --NewName "Database3"`

```json
 "Config": {
    "DatabaseNameMapping": {
      "DB1": "Database1",
      "DB2": "Database2",
      "DB3": "Database3"
    }
```

If an explicit mapping doesn't exist, the original database name will be used.  If you also have RestoreDatabaseNamePrefix/RestoreDatabaseNameSuffix specified, the explicit mapping will take priority.  The databases could also be added to the [IncludedDatabases list](https://github.com/DavidWiseman/sql-log-shipping-service/wiki/Initialization#includeexclude-databases) if you wanted to prevent other databases from being restored.

### Run

By default the config file will be updated when any command options are specified.  Running without any command options will run the service as a console application.  Instead of saving the config, it's possible to run the tool using the command options specified without saving the config.  This might be useful for an adhoc database restore.  

`LogShippingService.exe --Destination "Data Source=LOCALHOST;Integrated Security=True;Encrypt=True;Trust Server Certificate=True" --LogFilePath "\\BACKUPSERVER\Backups\SERVERNAME\{DatabaseName}\LOG" --Run`

Note: If the config file already exists, the settings will be used unless overridden in the command options.

### MaxThreads

Max threads to use for log restores & database initialization (Each can use up to MaxThreads threads).  Default is 5.

`LogShippingService --MaxThreads 5`

### EnableReinitialization

Automatically drops and re-initializes a log-shipped database when its log chain can no longer be continued.

Normally log shipping applies an unbroken sequence of transaction log backups. Occasionally that chain is permanently broken at the **source**, so no further logs can ever be applied to the existing copy. This happens when:

* The **source database is dropped and re-created** with the same name (a new database *incarnation* - the log backups have a newer `DatabaseCreationDate` and reset LSNs), or
* The **log chain is otherwise reset** - for example the recovery model is switched to `SIMPLE` and back to `FULL` (the next log backup begins a new chain - `BeginsLogChain`).

In both cases the log-shipped copy is stranded on the old chain. The only way to resume log shipping is to drop the copy and re-initialize it from a current full backup.

When `EnableReinitialization` is **on**, the tool detects this condition and performs that recovery automatically. When it is **off** (the default), the tool instead logs a clear error explaining that manual intervention is required, and does **not** drop anything.

> ⚠️ This option is **disabled by default** because recovery involves **dropping the destination database**. Only enable it once you are comfortable with that.

#### To enable:

`LogShippingService --EnableReinitialization true`

#### To disable:

`LogShippingService --EnableReinitialization false`

The setting is saved to `appsettings.json`. Restart the service for the change to take effect. It applies to all log-shipped databases.

#### What happens when enabled

When a broken chain is detected the tool will:

1. Confirm the destination database is in a **RESTORING** or **STANDBY** state. An `ONLINE` database is never dropped.
2. Clear any open connections (for a database in standby mode), subject to the [KillUserConnections](KillUserConnections) setting.
3. **Drop** the destination database.
4. **Re-initialize** it from the latest full backup (and differential, if available), then resume applying log backups.

Re-initialization uses the same source as normal initialization, so **it only runs when initialization is configured** (`FullFilePath`/`DiffFilePath`, or `SourceConnectionString`). If initialization is not configured, the database is **not** dropped and an error is logged instead.

#### What happens when disabled (default)

No database is dropped. The tool logs an error describing which database is affected and why the chain cannot continue. To recover manually, drop the log-shipped database and let the tool re-initialize it (or restore it yourself from a current backup).

#### Detection details

A log backup is treated as breaking the chain only when it genuinely belongs to a newer point than the last log restored - the tool compares the backup's `BackupFinishDate` against the last restored log, and requires either a newer `DatabaseCreationDate` (source re-created) or a new log chain (`BeginsLogChain`) that cannot be bridged. This guards against acting on a stale or out-of-order backup file. A database whose log chain is intact continues to log ship normally and is never re-initialized.

#### Audit log

Re-initialization events - both *"was re-initialized"* and *"requires manual re-initialization"* - are written to a dedicated log at `Logs/reinitialization-*.txt`, in addition to the main log, so this rare but significant activity is easy to find and audit.


