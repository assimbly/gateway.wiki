The **Activemq component** send messages to or receives messages from an [ActiveMQ](https://activemq.apache.org/) broker.

## URI

Name of a queue or topic

## URI Examples

for a queue named 'order' just add

`order`

for a queue named 'order' you must include the topic: prefix

`topic:order`

### Example: Creating endpoint for a queue

![From_Endpoint_ActiveMQ](https://github.com/assimbly/documentation/blob/master/components/activemq/From_Endpoint_ActiveMQ.JPG)

## Connection

In order to make a connection to the Broker you first need to create an [ActiveMQ connection](https://github.com/assimbly/gateway/wiki/connection-activemq). This connection is required.

## Common options

For all options, see
[Camel documentation](https://camel.apache.org/components/latest/activemq-component.html)
