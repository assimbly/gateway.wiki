Assimbly can be set up for different types of deployment. There are many ways to perform a deployment of the gateway and this depends on the use case and environment. Typically a standalone gateway is set up for _development_. A single gateway with database for _test_ and multiple gateways for _acceptance_ or _production_.

## Java

* Asismbly gateway until version 3.0.0 needs Java 8 (1.8)
* Assimbly gateway from version 3.1.0 needs Java 11


# Standalone gateway

Assimbly can be deployed as a standalone application. This can be done if you need easy installation (as explained in the user guide) for example on your laptop, development server or application server.

![Standalone Setup](https://github.com/assimbly/documentation/blob/master/Assimbly_Standalone_Setup.jpg)

## Typical environments

laptop, development

## Setup

The easiest is to put the startup parameter: 

`java -jar gateway{version}.jar`

in a .bat or .sh file and run from the terminal.

Check the [user guide](https://github.com/assimbly/gateway/wiki/user-guide) for all installation options.

# Single gateway

Another setup is to use a central database like MySQL or PostgreSQL. In this setup each instance has the same configuration. You're also able to run a flow on multiple servers (if the protocols used in the flow allow it) or use another instance as backup instance.

![CentralDatabase_Setup](https://github.com/assimbly/documentation/blob/master/Assimbly_CentralDatabase_Setup.jpg.jpg)

## Typical environments

Test

## Setup

1) Have a database running with the schema 'gateway'. For example in MySQL:
       
`CREATE DATABASE gateway;`

2) Run the gateway with for example a Windows Service or Linux Daemon. For example

```
java -jar gateway{version}.jar 
        --spring.datasource.url=jdbc:mysql://localhost:3306/gateway 
        --spring.datasource.username=myUsername
        --spring.datasource.password=myPassword
```

The url is a JDBC url of an external database (for example MySQL, PostgreSQL, Oracle or MSSQL)



# Multiple gateways

In this setup (available from 1.8) you can startup an instance with a specific gateway name. If the name doesn't exist the gateway automatically is created, otherwise a new instance is used (similar to the setup above). When another gateway is created this will show and run only the flows of this gateway instance.

![Assimbly_MultipleGateway_Setup.jpg](https://github.com/assimbly/documentation/blob/master/Assimbly_MultipleGateway_Setup.jpg)

## Typical environments

Acceptance and production

## Setup

1) Have a database running with the schema 'gateway'. For example in MySQL:
       
`CREATE DATABASE gateway;`

2) Run the gateway with for example a Windows Service or Linux Daemon. 

For example a instance "Gateway1" (Can be any name)

```
java -jar gateway{version}.jar 
        --application.gateway.name=Gateway1
        --server.port=8083
        --application.gateway.base-directory=/path/todir
        --spring.datasource.url=jdbc:mysql://host:3306/gateway 
        --spring.datasource.username=myUsername
        --spring.datasource.password=myPassword
```

And another instance

```
java -jar gateway{version}.jar 
        --application.gateway.name=Gateway2
        --server.port=8084
        --application.gateway.base-directory=/path/todir
        --spring.datasource.url=jdbc:mysql://host:3306/gateway 
        --spring.datasource.username=myUsername
        --spring.datasource.password=myPassword
```

Note that the instance can run on the same server (and then can have the same port) or on another server.

The url is a JDBC url of an external database (for example MySQL, PostgreSQL, Oracle or MSSQL)

3) When running in this mode, each gateway instance has its own flows, but shares other settings (services, headers, certificates)


# Multiple gateways (Microservices)

Assimbly is a JHipster application. We may support Jhipster microservices setup in the future (see https://www.jhipster.tech/microservices-architecture/)

![Assimbly_Cloud_Setup.jpg](https://github.com/assimbly/documentation/blob/master/Assimbly_Cloud_Setup.jpg)


