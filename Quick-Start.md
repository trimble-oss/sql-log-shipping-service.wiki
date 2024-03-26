* Review the [Prerequisites](../wiki/Prerequisites)
* Extract the application binary files. 

    e.g. `C:\sql-log-shipping-service`
* Create appsettings.json file by renaming one of the provided template files to appsettings.json.
    * For UNC paths.  Use [appsettings.json.unc.example](https://raw.githubusercontent.com/trimble-oss/sql-log-shipping-service/main/appsettings.json.unc.example) as a starting point.
    * For Azure blob (BACKUP TO URL).  Use [appsettings.json.unc.example](https://raw.githubusercontent.com/trimble-oss/sql-log-shipping-service/main/appsettings.json.azure.example) as a starting point.
* Edit the *appsettings.json* config file.

    ***LogFilePath** & **Destination** need to be updated.  LogFilePath should use the `{DatabaseName}` token as a placeholder for the database name.  The Destination is the connection string for the target server in your log shipping configuration*.  For Azure Blob, the *ContainerUrl* and *SASToken* need to be updated.

    e.g. ` "LogFilePath": "\\\\BACKUPSERVER\\Backups\\SERVERNAME\\{DatabaseName}\\LOG",`

    or `"LogFilePath": "LOG/SERVERNAME/{DatabaseName}/",`

    :warning: ***For UNC paths, the backslash character needs to be encoded.  `\` becomes `\\`.  A double backslash `\\` becomes `\\\\`.***

* Review the [initialization](../wiki/Initialization) section if you want this tool to restore your full/diff backups to initialize log shipping. This can also automatically add any new databases to your log shipping configuration.

* Install as a service

    To install as a service, use [sc create](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/sc-create) (Change the **binpath** as required.):
    Group Managed Service Account example:

    `sc.exe create "LogShippingService" binpath="C:\sql-log-shipping-service\LogShippingService.exe" start=delayed-auto obj=DOMAIN\LogShippingGMSA$`

    Regular Domain User example:

    `sc.exe create "LogShippingService" binpath="C:\sql-log-shipping-service\LogShippingService.exe" start=delayed-auto obj=DOMAIN\LogShippingUser password=YourPasswordHere`

    *You can omit obj and password to run as `LocalSystem`, but it's recommended to use a domain account for Windows authentication.*

* Start the service

    `net start LogShippingService`

* Review the log

    The *Logs* folder contains a log of what the service is doing.
