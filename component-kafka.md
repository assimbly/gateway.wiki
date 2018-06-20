The Kafka component sends messages to or receives messages from a Kafka broker.

## URI

server:port

## URI Examples

localhost:9092

## Common options

Most common options are

* topic=nameoftopic
* brokers=servername:port

Not to make consuming work the second option is required on a to endpoint.

For all options, see
[Camel documentation](https://github.com/apache/camel/blob/master/components/camel-kafka/src/main/docs/kafka-component.adoc)