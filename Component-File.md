The file component pick up files from a directory or saves files to a directory. This helps to provide an assynchronous mechanism between two parties.

## URI

Name of the queue

## URI Examples

`test`
    
You can give the queue any name.

## Common options

For enabling scheduling you can use the following options:

scheduler=quartz2
scheduler.cron=0/2+*+*+*+*+?

This wil read a file every two seconds. For more on cron expression, see [https://www.freeformatter.com/cron-expression-generator-quartz.html](https://www.freeformatter.com/cron-expression-generator-quartz.html)

For all options, see
[Camel documentation](https://github.com/apache/camel/blob/master/camel-core/src/main/docs/vm-component.adoc)
