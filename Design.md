
Assimbly gateway is a web application built with [Jhipster](https://www.jhipster.tech/) this means:

* The backend = Spring boot/Java
* The frontend = Angular/Typescript

There are three interfaces for Assimbly:

1. User Interface: A user can browse to the hosted URL to configure and manage Assimbly
2. REST API: An external program can call the REST endpoints
3. Java API: All REST endpoints have a Java interface

![Assimbly Design](https://github.com/assimbly/documentation/blob/master/Assimbly_Design.jpg)

## Assimbly Connector

The major dependency of the Gateway is [Assimbly Connector](https://github.com/assimbly/connector). It contains several integration modules like Apache ActiveMQ and Apache Camel. 

The connector is the part which handles the messages configured in the web application. As input for the configuration of the endpoints it can take XML, JSON or YAML files. 

![Assimbly Design Connector](https://github.com/assimbly/documentation/blob/master/Assimbly_Design_Connector.jpg)

The connector is a separate module with its own Java API (interface). It can thus also be used by other Java programs. 

## Assimbly database

The database used by default is H2 which runs embedded. It is also possible to run MySQL as a separate instance.