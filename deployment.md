Assimbly can be set up for different types op deployment:

# Single gateway (Standalone)

Assimbly can be deployed as a standalone application. This can be done if you need easy installation (as explained in the user guide) for example on your laptop, test server or application server.

![Standalone Setup](https://github.com/assimbly/documentation/blob/master/Assimbly_Standalone_Setup.jpg)

# Single gateway (Central Database)

Another setup is to use MySQL as a central database. In this setup each instance has the same configuration. You're also able to run a flow on multiple servers (if the protocols used in the flow allow it) or use another instance as backup instance.

![CentralDatabase_Setup](https://github.com/assimbly/documentation/blob/master/Assimbly_CentralDatabase_Setup.jpg.jpg)

# Multiple gateways (Central Database)

In this setup (available from 1.8) you can startup an instance with a specific gateway name. If the name doesn't exist the gateway automatically is created, otherwise a new instance is used (similar to the setup above). When another gateway is created this will show and run only the flows of this gateway.

![Assimbly_MultipleGateway_Setup.jpg](https://github.com/assimbly/documentation/blob/master/Assimbly_MultipleGateway_Setup.jpg)

# Multiple gateways (Microservices)

Assimbly is a JHipster application. We may support Jhipster microservices setup in the future (see https://www.jhipster.tech/microservices-architecture/)

![Assimbly_Cloud_Setup.jpg](https://github.com/assimbly/documentation/blob/master/Assimbly_Cloud_Setup.jpg)
