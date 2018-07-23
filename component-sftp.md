The SFTP component send messages to or receives messages from an SFTP Server.

## URI

host/directoryName

or 

host:port/directoryName

or 

username@host/directoryName

## URI Examples

`server/order`

## Common options

Most common options are username and password

For enabling scheduling you can use the following options:

scheduler=quartz2
scheduler.cron=0/2+*+*+*+*+?

This wil read a file every two seconds

For all options, see
[Camel documentation](https://github.com/apache/camel/blob/master/components/camel-http4/src/main/docs/http4-component.adoc)
