The FTPS component send messages to or receives messages from an FTPS Server.

## URI

host/directoryName

or 

host:port/directoryName

or 

username@host/directoryName

## URI Examples

`server/order`

## Common options

Example of most common options:

username=johndoe (this option isn't needed when using the URI: username@server/directory) 
password=secret
delete=true (Will delete file on FTPS server after consuming)

### Using a certificate

Nowadays mostly (explicit)TLS is used. For this you can use the following options:

ftpClient.trustStore.file=./src/test/resources/server.jks
ftpClient.trustStore.password=password"

[How to create a keystore/jks file](https://github.com/assimbly/gateway/wiki/How-to-create-a-keystore)

For enabling scheduling you can use the following options:

scheduler=quartz2
scheduler.cron=0/2+*+*+*+*+?

This wil read a file every two seconds. For more on cron expression, see [https://www.freeformatter.com/cron-expression-generator-quartz.html](https://www.freeformatter.com/cron-expression-generator-quartz.html)

### References

Check [Filezilla](https://filezilla-project.org/) for a FTP server with FTPS support.

for all options:

[Camel documentation](https://github.com/apache/camel/blob/master/components/camel-ftp/src/main/docs/ftps-component.adoc)

