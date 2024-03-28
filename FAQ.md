### How do I pause log shipping?

Stop the service. e.g. 

`net stop LogShippingService`

### Why does the service take a long time to shutdown?

The service will do a graceful shutdown allowing any in progress restore operations to complete.  You can use tools like `sp_WhoIsActive` or `sp_BlitzWho` to check for restore operations that are still running.

### Can I use this with S3 buckets instead of Azure blob?

This feature was introduced in SQL Server 2022.  The current version of this tool doesn't support RESTORE from URL with S3.    A workaround for this is to use a [File Gateway](https://aws.amazon.com/storagegateway/file/).