The **FTP component** send messages to or receives messages from an FTP Server.

## Path

The endpoint path can have several formats:

`host/directoryName`

or 

`host:port/directoryName`

or 

`username@host/directoryName`

## Path Examples

`server/order`

## Screenshot

![From_Endpoint_FTP](https://github.com/assimbly/documentation/blob/master/components/ftp/FROM_ENDPOINT_FTP.JPG)

# Testing

For local testing you can install freeFTPd as a local FTP/SFTP server:

[freeFTPd Download](http://www.freesshd.com/?ctt=download)

[Installing and configuring freeFPTd](https://support.vyopta.com/hc/en-us/articles/360035160993-Vyopta-Monitoring-Installing-and-Configuring-freeFTPd)


## Common options

Example of most common options:

* username=johndoe (this option isn't needed when using the URI: username@server/directory) 
* password=secret
* delete=true (Will delete file on FTP server after consuming)

For enabling scheduling you can use the following options:

scheduler=quartz2
scheduler.cron=0/2+*+*+*+*+?

This wil read a file every two seconds. For more on cron expression, see [https://www.freeformatter.com/cron-expression-generator-quartz.html](https://www.freeformatter.com/cron-expression-generator-quartz.html)

For all options, see [Camel documentation](https://camel.apache.org/components/latest/ftp-component.html).
