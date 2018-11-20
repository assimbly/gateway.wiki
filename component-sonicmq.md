The SonicMQ component sends messages to or receives messages from a SonicMQ broker. It is an extension on the SJMS component, so it inherits all options.

Note: Because it's pure JMS implementation it doesn't support XQmessages (If just clearing a queue you can use the option allowNullBody=true)

## URI

Name of queue or topic

## URI Examples

for a queue named 'order' just add

`order`

for a topic named 'order' you must include the topic: prefix

`topic:order`

## Services

In order to make a connection to a running broker you first need to create a service of type "[Sonic MQ connection](https://github.com/assimbly/gateway/wiki/service-sonicmq)". This service is required.

## Common options

When producer needs a "Reply_TO" to a temporary queue the following option need to be set:

exchangePattern=InOut

You may need to add this to both From and To endpoint when working with multiple queues.

For all options, see
[Camel documentation](https://github.com/apache/camel/blob/master/components/camel-jms/src/main/docs/jms-component.adoc)