The **FTPS component** send messages to or receives messages from an FTPS Server.

## Path

The endpoint path can have several formats:

`host/directoryName`

or 

`host:port/directoryName`

or 

`username@host/directoryName`

## Path Examples

`server/order`

# Testing

For local testing you can install freeFTPd as a local FTP/SFTP server:

[freeFTPd Download](http://www.freesshd.com/?ctt=download)
[Installing and configuring freeFTPd](https://support.vyopta.com/hc/en-us/articles/360035160993-Vyopta-Monitoring-Installing-and-Configuring-freeFTPd)

Alternatively has FileZilla Server also support for FTPS.

## Common options

Example of most common options:

username=johndoe (this option isn't needed when using the URI: username@server/directory) 
password=secret
delete=true (Will delete file on FTPS server after consuming)

### Using a certificate?

Nowadays mostly (explicit)TLS is used. Assimbly has TLS support build-in.

[How to work with TLS Certificates?](https://github.com/assimbly/gateway/wiki/TLS-Certificates)

### Scheduling

For enabling scheduling you can use the following options:

scheduler=quartz2
scheduler.cron=0/2+*+*+*+*+?

This wil read a file every two seconds. For more on cron expression, see [https://www.freeformatter.com/cron-expression-generator-quartz.html](https://www.freeformatter.com/cron-expression-generator-quartz.html)

### References

Check [Filezilla](https://filezilla-project.org/) for a FTP server with FTPS support.

For all options: [Camel documentation](https://camel.apache.org/components/latest/ftps-component.html).

