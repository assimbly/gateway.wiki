The **Activemq component** send messages to or receives messages from an [ActiveMQ](https://activemq.apache.org/) broker.

## URI

Name of a queue or topic

## URI Examples

for a queue named 'order' just add

`order`

for a queue named 'order' you must include the topic: prefix

`topic:order`

### Screenshot: Creating endpoint for a queue

![From_Endpoint_ActiveMQ](https://github.com/assimbly/documentation/blob/master/components/activemq/From_Endpoint_ActiveMQ.JPG)

## Service

In order to make a connection to an ActiveMQ Broker you first need to create a service of type "[ActiveMQ connection](https://github.com/assimbly/gateway/wiki/service-activemq)". This service is required.

## Common options

For all options, see
[Camel documentation](https://camel.apache.org/components/latest/activemq-component.html)
