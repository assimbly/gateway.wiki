The **IBMMQ component** sends messages to or receives messages from a IBMMQ broker (formerly WebsphereMQ). It is an extension on the SJMS component, so it inherits all options.

## URI

Name of queue or topic

## URI Examples

for a queue named 'order' just add

`order`

for a topic named 'order' you must include the topic: prefix

`topic:order`

![To-Endpoint-IBMMQ](https://github.com/assimbly/documentation/blob/master/IBMMQ_Endpoint.JPG)



## Services

In order to make a connection to a running broker you first need to create a service of type "[IBMMQ connection](https://github.com/assimbly/gateway/wiki/service-ibmmq)". This service is required.

## Common options

When producer needs a "Reply_TO" to a temporary queue the following option need to be set:

exchangePattern=InOut

You may need to add this to both From and To endpoint when working with multiple queues.

For all options, see
[Camel documentation](https://github.com/apache/camel/blob/master/components/camel-jms/src/main/docs/jms-component.adoc)