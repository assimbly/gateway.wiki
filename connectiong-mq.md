The MQ connection creates a (shared) connection to an JMS broker. 

## Fields

_URL_

The basic URL is _tcp://host:port_

_Examples:_

* tpc://localhost:61616
* (tcp://localhost:61616,amqp://localhost:61617)

_Username_

The username to connect to the JMS Broker

_Password_

The password to connect to the JMS Broker

_Provider_

The broker provider. For example:

1. ActiveMQ Classic
2. ActiveMQ Artemis
3. AMQ (7.x or newer)

Other JMS Brokers like [SonicMQ](https://github.com/assimbly/gateway/wiki/component-sonicmq) or [IBMMQ](https://github.com/assimbly/gateway/wiki/component-ibmmq) are supported through their own component.

Notes: 

* On an authorized client you need username and password. If not needed you can delete them from the service properties.

### Screenshot

![SJMS](https://github.com/assimbly/documentation/blob/master/services/sjms/SJMS_Connection.JPG)