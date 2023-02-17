# User guide

This user guide explains Assimbly in detail. First part is about installation and logging. Further the guide follows the user interface of Assimbly. The last part explains how to use REST clients. If you just want to start creating integrations follow the [Quick Start](https://github.com/assimbly/gateway/wiki/quick-start).

## Installation

The easiest way to install Assimbly is to follow the [Quick Start](https://github.com/assimbly/gateway/wiki/quick-start).

Other ways of [installation](https://github.com/assimbly/gateway/wiki/Installation) include using PowerShell, Windows Service or Docker.
 

## Command Line Parameters

Assimbly support several [command line parameters](https://github.com/assimbly/gateway/wiki/Command-Line-Parameters).

## Logging

There are three ways to view the logging of Assimbly

1. **Command Line**: When started from command line (with java -jar) you see the log in the terminal.
2. **File System**: The log file of Assimbly is by default created in the user.home directory:

`${user.home}/.assimbly/logs/%d{yyyy-MM-dd}.assimbly.log`

On Windows for example: C:\Users\username\\.assimbly\logs\2019-01-01.assimbly.log. 

3. **GUI**. It's also possible to view the log within the web interface:

          Administration --> Log viewer

[More info](https://github.com/assimbly/gateway/wiki/Logging)


# What is an integration?

Assimbly is a tool to create and run integrations. 

But what is an integration? In Assimbly it's the end-to-end way to integrate software. Software can be anything like an application, a database, a directory or an API. Assimbly ensures that data flows from a source, throught various processing steps, to one or multiple destinations. 

An example is the order flow of a supermarket.

**Order flows steps:**
```
 1. ERP database (The source)
 2. Connect the source to a queue
 3. Inbox queue
 4. Log message
 5. Transform message
 6. Outbox queue
 7. Connect queue to the destination
 8. Destination (API of a supplier)
```

All these steps together form the integration.

### What is a integration function?

In practice some integration steps can best performed by specialized modules, each specialized in a specific integration function:

* **Connector**: Connects endpoints
* **Route**: Process message through integration patterns
* **Broker**: Transport through queues and topics

In our example:

* Get data from the ERP System --> Connector
* Inbox queue --> Broker
* Perform actions (like log or transform) --> Route
* Outbox queue --> Broker
* Send data to a REST API --> Connector

In Assimbly "Connectors", "Routes" and "Broker" can be configured (and run) independently.

# User interface

The UI consists of:

1. Flows
2. Broker
3. Settings
4. Administration
5. Account

# Flows

A flow processes messages through various steps. On the flows manage page all flows are listed. 

There are two types of flows:

1. A connector
2. A route

A flow is in the background executed as a [Camel route](https://camel.apache.org/manual/routes.html), so why is it called a flow? There are several reasons for this:

1. A flow consist of one or more routes. It's a collection of routes.
2. A flow is on a higher level, making it easier to configure.
3. A flow API is build on top of the Camel routes. Thus a REST API can be used to configure and manage flows.


## Connector

A connector flow connects endpoints. Its starts at the _from endpoint_ and ends at the _to endpoint_. If something goes wrong the message is send to an _error endpoint_. The error endpoint is obligatory, so the message can always be delivered.

On the Connector page you can configure and manage connector flows. These connector flows are a bridge between various [Apache Camel Components](https://camel.apache.org/components/latest/). 

[More info on Connectors](https://github.com/assimbly/gateway/wiki/Connector)

## Route 

**from 3.7.0**

Routes define the integration flow. It's typically a flow (service) you can find on an Enterprise Service Bus. 

On the flows page you can configure and manage route flows. These flows perform all kind of [enterprise integration patterns](https://camel.apache.org/components/3.15.x/eips/enterprise-integration-patterns.html). 

[More info on Routes](https://github.com/assimbly/gateway/wiki/Route)

# Broker

On the broker page you can configure and manage an embedded [ActiveMQ](https://activemq.apache.org/) broker. Both [ActiveMQ Classic](https://activemq.apache.org/components/classic/) (v5) and [ActiveMQ Artemis](https://activemq.apache.org/components/artemis/) are supported.

The default broker is ActiveMQ Artemis, but this can be switched in the GUI.

[More info on Broker](https://github.com/assimbly/gateway/wiki/Broker)

# Settings

Settings are configuration that can be used generally.

## Gateway

In Assimbly a gateway is a collection of flows or queues (broker). Basicly Assimbly is a message gateway with the following characteristics:

1. Link: it's a link between endpoints, allow them to share information and bypass certain protocols.
2. Portal: it's a point of access.
3. Message: Messages are central. Messages mostly have a payload (for example a XML) and some headers.

Assimbly gateway tries to fulfill these characteristics as it acts as a portal for one or more endpoints. These endpoints are for example an application, a broker or a location. Endpoints that are linked together form a flow. 

[More info on Gateway](https://github.com/assimbly/gateway/wiki/Gateway)

## Environment variables

Environment variables make is possible to set values specific for an environment. When the variable is set it can be used with a flow.

[More info](https://github.com/assimbly/gateway/wiki/Environment-Variables)


## Certificates (TLS)

Assimbly has SLL/TLS support build-in. This can be used by several components like:

* [HTTPS](https://github.com/assimbly/gateway/wiki/component-http)
* [SFTP](https://github.com/assimbly/gateway/wiki/component-sftp)
* [FTPS](https://github.com/assimbly/gateway/wiki/component-ftps)
* [IMAPS](https://github.com/assimbly/gateway/wiki/component-imap)
* [SMTPS](https://github.com/assimbly/gateway/wiki/component-smtps)
* [KAFKA](https://github.com/assimbly/gateway/wiki/component-kafka)
* [NETTY / NETTY-HTTP](https://github.com/assimbly/gateway/wiki/component-netty4)
* [VERTX-HTTP](https://github.com/assimbly/gateway/wiki/component-vertx-http)

You can add certifcates through:

Settings --> Certificates

Certificates in the certificate store are automatically detected by a flow. You can specifically choose to only use the keystore or truststore by adding the "SSLContextParameter" option to a flow with the value #keystore or #truststore.

[More info on Security (TLS)](https://github.com/assimbly/gateway/wiki/TLS-Certificates)


# Administration

Administration contains pages to administer Assimbly

1.  **User Management** Add, Edit or Delete users. User have either admin rights (manage and configure flows) or user rights (only manage flows).
2.  **Metrics** Application metrics like CPU, Memory and number of threads.
3.  **Health** Health endpoint like DiskSpace. Also available as REST Endpoint.
4.  **Deployment** Import/Export of gateway or flows.
4.  **Configuration** The application configuration (application.yml). This can be overwritten on startup.
5.  **Maintenance** At the maintenance page you set a flow into maintenance mode. Choose the time the flows are paused. When the timer is finished the flows are automatically started again.
6.  **Audits** Audit log of login of users.
7.  **Logs** Application log of each class.
8.  **Log viewer** Shows the last lines of the log file.
9.  **API** All REST API endpoints.
10. **Database** Database client (not in production mode).


# Data Offloading

Data offloading let you collect events and store the events.

[More info on data offloading](https://github.com/assimbly/gateway/wiki/offloading)


# Clients

## REST Client

Assimbly has an extensive REST API. This means that all functionality in the GUI can also be call from any REST client. More information can be found:

[How to call Assimbly from an external REST client?](https://github.com/assimbly/gateway/wiki/REST-Clients)

## Hawtio

[Hawtio](https://hawt.io/) is a web console to monitor and manage Java applications.

Usage:

* Download the latest app [release](https://github.com/hawtio/hawtio/releases)
* Start Hawtio: java -jar hawtio-app-2.X.X.jar --port 8090
* Connect to Assimbly for example: http://localhost:8080/management/jolokia

