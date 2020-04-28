The **AmazonMQ component** send messages to or receives messages from an AmazonMQ broker. The component is based on the ActiveMQ component so it inherits all options.

## URI

Name of queue or topic

## URI Examples

for a queue named 'order' just add

`order`

for a queue named 'order' you must include the topic: prefix

`topic:order`

## Service

In order to make a connection to a running broker there are two options. Either you choose a broker gateway which started an embedded ActiveMQ broker. Then no service (connection) is needed. 

If you are connection to a remote ActiveMQ Broker you first need to create a service of type "[ActiveMQ connection](https://github.com/assimbly/gateway/wiki/service-activemq)". This service is then required.".

## Common options

For all options, see
[Camel documentation](https://github.com/apache/camel/blob/master/components/camel-jms/src/main/docs/jms-component.adoc)
