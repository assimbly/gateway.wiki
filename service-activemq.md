The ActiveMQ service creates a (shared) connection to an ActiveMQ broker

## Required fields

* url

## Example

* url (jms/openwire): tcp://localhost:61616?maximumConnections=1000&wireFormat.maxFrameSize=104857600
* url (amqp): amqp://localhost:5672?maximumConnections=1000&wireFormat.maxFrameSize=104857600
* url (stomp): stomp://localhost:61613?maximumConnections=1000&wireFormat.maxFrameSize=104857600
* url (mqtt): mqtt://localhost:1883?maximumConnections=1000&wireFormat.maxFrameSize=104857600
