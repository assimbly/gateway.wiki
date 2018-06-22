The activemq component send messages to or receives messages from an ActiveMQ broker.

## URI

Name of queue or topic

## URI Examples

for a queue named 'order' just add

`order`

for a queue named 'order' you must include the topic: prefix

`topic:order`

## Connection

In order to make a connection to a running broker there are two options. Either you choose a broker gateway which started an embedded ActiveMQ broker. Then no connection is needed. If you are connection to a remote ActiveMQ Broker you first need to create a service of type "Active MQ connection".

## Common options

For all options, see
[Camel documentation](https://github.com/apache/camel/blob/master/components/camel-jms/src/main/docs/jms-component.adoc)
