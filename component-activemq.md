The **Activemq component** send messages to or receives messages from an [ActiveMQ](https://activemq.apache.org/) broker.

## URI

Name of queue or topic

## URI Examples

for a queue named 'order' just add

`order`

for a queue named 'order' you must include the topic: prefix

`topic:order`

### Screenshot: Creating endpoint for queue Test3

![From_Endpoint_ActiveMQ](https://github.com/assimbly/documentation/blob/master/components/activemq/From_Endpoint_ActiveMQ.JPG)

## Service

In order to make a connection to a running broker there are two options. Either you choose a broker gateway which started an embedded ActiveMQ broker. Then no service (connection) is needed. 

If you are connection to a remote ActiveMQ Broker you first need to create a service of type "[ActiveMQ connection](https://github.com/assimbly/gateway/wiki/service-activemq)". This service is then required.".

## Common options

For all options, see
[Camel documentation](https://github.com/apache/camel/blob/master/components/camel-jms/src/main/docs/jms-component.adoc)
