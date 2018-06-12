The ActiveMQ service creates a (shared) connection to an ActiveMQ broker

## Required fields

* url

## Example

* url (jms/openwire): tcp://win81:61616?maximumConnections=1000&wireFormat.maxFrameSize=104857600
* url (amqp): amqp://win81:5672?maximumConnections=1000&wireFormat.maxFrameSize=104857600
* url (stomp): stomp://win81:61613?maximumConnections=1000&wireFormat.maxFrameSize=104857600
* url (mqtt): mqtt://win81:1883?maximumConnections=1000&wireFormat.maxFrameSize=104857600
