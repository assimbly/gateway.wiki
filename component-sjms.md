The SJMS component send messages to or receives messages to a JMS broker.

## URI

Name of queue or topic

## URI Examples

for a queue named 'order' just add

`order`

for a queue named 'order' you must include the topic: prefix

`topic:order`

## Service

For the SJMS a [MQ Connection](https://github.com/assimbly/gateway/wiki/service-mq) is also needed (this sets up the connection factory). At least the broker url is needed and when used by the broker also an username and password.

When using "Artemis" as embedded broker use the properties from the broker.xml (otherwise just use the url:  tcp://localhost:61616)

## Screenshot

![To-Endpoint-SJMS](https://github.com/assimbly/documentation/blob/master/components/sjms/TO_ENDPOINT_SJMS.JPG)




## Common options

For all options, see
[Camel documentation](https://github.com/apache/camel/blob/master/components/camel-jms/src/main/docs/jms-component.adoc)