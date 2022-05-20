The **AMQPS component** send messages to or receives messages from an AMQP broker over a SSL/TLS connection.

## Path

Name of queue or topic

### Path Examples

For a queue named 'order' just add:

`order`

For a topic named 'order' you must include the 'topic:' prefix"

`topic:order`

### Screenshot: Creating an endpoint

![TO_ENDPOINT_AMQP](https://github.com/assimbly/documentation/blob/master/components/amqp/TO_ENDPOINT_AMQP.JPG)

## SSL/TLS

AMQPS makes use of the build-in Certificate store of Assimbly. More info you find [here](https://github.com/assimbly/gateway/wiki/TLS-Certificates)

## Connection

To connect to a remote AMQP Broker you first need to create an [AMQP connection](https://github.com/assimbly/gateway/wiki/connection-amqp). This connection is required.

## Common options

clientId 

For all options, see [Camel documentation](https://camel.apache.org/components/latest/amqp-component.html).
