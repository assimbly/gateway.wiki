## What are connections?

Connections are components to connect to an external system. On a connector flow autodetects if a connection is required for a component or not. For example the file component has no connection, because everything can be configured through options. Other components for example to connect to a broker or database, needs a configured connnection.


## What types of connections are there?

Assimbly supports the following connections:

* [ACTIVEMQ](https://github.com/assimbly/gateway/wiki/connection-activemq)
* [AMAZONMQ](https://github.com/assimbly/gateway/wiki/connection-amazonmq)
* [AMQP](https://github.com/assimbly/gateway/wiki/connection-amqp)
* [IBMMQ](https://github.com/assimbly/gateway/wiki/connection-ibmmq)
* [JDBC](https://github.com/assimbly/gateway/wiki/connection-jdbc)
* [SONICMQ](https://github.com/assimbly/gateway/wiki/connection-sonicmq)
* [MQ](https://github.com/assimbly/gateway/wiki/connectiong-mq)


## How to create a connection?

There are two ways to create a connection:

1) Flows --> Connections --> Create Connection
2) Flows --> Manage --> Create flow --> Endpoint (From/To/Error) --> Connection (if needed)

Click on the connection type in the previous paragraph on how to create a specific connection.

