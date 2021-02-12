## What are services?

Services are additional functions for a component. Assimbly autodetects if a service is required for a component or not. For example the file component has no service, because everything can be configured through options. For some other component a service is needed, mainly for connecting to a broker or database.

## What types of services are there?

Assimbly supports the following services:

* [ACTIVEMQ](https://github.com/assimbly/gateway/wiki/service-activemq)
* [AMAZONMQ](https://github.com/assimbly/gateway/wiki/service-amazonmq)
* [AMQP](https://github.com/assimbly/gateway/wiki/service-amqp)
* [IBMMQ](https://github.com/assimbly/gateway/wiki/service-ibmmq)
* [JDBC](https://github.com/assimbly/gateway/wiki/service-jdbc)
* [SONICMQ](https://github.com/assimbly/gateway/wiki/service-sonicmq)
* [MQ](https://github.com/assimbly/gateway/wiki/service-mq)


## How to create a service?

There are two ways to create a service:

1) Settings --> Services--> Create Service
2) Flows --> Create flow --> Endpoint (From/To/Error) --> Service

Click on the service type in the previous paragraph on how to create a specific service.

