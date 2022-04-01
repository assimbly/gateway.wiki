# User guide

This user guide explains Assimbly in detail. First part is about installation and logging. Further the guide follows the GUI of Assimbly. The last part explains how to use REST clients. If you just want to start creating integrations follow the [quick start](https://github.com/assimbly/gateway/wiki/quick-start).

## Installation

### Prerequisites

[Java](https://adoptopenjdk.net/) (Version 11)

### Standalone

1) Get the latest [release](https://github.com/assimbly/gateway/releases).
2) Open a terminal.
3) CD to the directory which contains "gateway-[version].jar" (for example: cd C:\users\user\Download).
4) Start the application:

`java -jar gateway-[version].jar`

See the [Quick Start](https://github.com/assimbly/gateway/wiki/quick-start) to start a local Assimbly from command line in detail.

### Windows Powershell
 
Install Assimbly including Java using a Powershell script:

1) [Download](https://github.com/assimbly/documentation/releases/download/1.0.0/install_assimbly.ps1) the script.
2) Open a [Powershell](https://github.com/PowerShell/PowerShell) and cd  to download directory (for example cd "C:\users\myusername\Downloads").
3) Run the script:

`.\install_assimbly.ps1`

### Windows Service

Assimbly can also be installed as a Windows Service. 

1) Download [winsw](https://github.com/kohsuke/winsw/releases)
2) Rename "gateway-version.jar" to "gateway.jar"
3) Rename winsw file WinSW.NET4 to "gateway.exe"
4) Create a configuration XML file:

```xml
 <configuration>
	<!-- Mandatory fields -->
	<id>assimbly-gateway</id>
	<name>Assimbly Gateway</name>
	<description>Message gateway</description>
	<!-- Set alternative path to Java executable -->
    <!--<executable>D:\gateway\java\jdk11\bin\java.exe</executable>-->
	<executable>java</executable>
	<!-- Optional fields. For all options check: https://github.com/kohsuke/winsw -->
    <arguments>-Dserver.port=8090 -jar "gateway.jar"</arguments>	
	<startmode>Automatic</startmode>
	<logpath>%BASE%\logs</logpath>
	<log mode="roll-by-time">
	  <pattern>yyyyMMdd</pattern>
	</log>
 </configuration>
```
5) Open CMD as administrator and cd to the gateway directory then use following command:
   
`         gateway.exe install`

Note: Alternatively you can use [nssm](https://nssm.cc/) to install Assimbly as a Windows service.


### Docker

Note: The docker will start an older 1.x version of Assimbly (will be updated)

Assimbly can also be started from Docker:

docker run --name assimbly -p 8080:8080 skin27/assimbly:latest

When started, the gateway can be reached at the following URL:

[http://localhost:8080](http://localhost:8080)

[More info](https://github.com/assimbly/gateway/wiki/Docker)


## Command Line Parameters

Assimbly support several command line parameters. 

[More info](https://github.com/assimbly/gateway/wiki/Command-Line-Parameters)


## Logging

There are three ways to view the logging of Assimbly

1. **Command Line**: When started from command line (with java -jar) you see the log in System.out.
2. **File System**: The log file of Assimbly is by default created in the user.home directory:

`${user.home}/.assimbly/logs/%d{yyyy-MM-dd}.assimbly.log`

On Windows for example: C:\Users\username\.assimbly\logs\2019-01-01.assimbly.log. 

3. **GUI**. It's also possible to view the log within the browser:

          Administration --> Log viewer

[More info](https://github.com/assimbly/gateway/wiki/Logging)

# What is an integration?

Assimbly is a tool to create and run integrations. But what is an integration? In Assimbly it's the end-to-end way to integrate software. Software can be anything like applications, database, directories or API's. The data needs to go from one or multiple sources, throught various processing steps to one or multiple destinations. Consider an order of a supermarket:

Source (ERP database) --> connector --> inbox queue --> log message --> transform --> outbox queue --> connector --> Destination (API of supplier)

All these steps together form the integration.

### What is a integration function?

In practice some integration steps can best performed by specialized modules, each specialized in a specific integration function:

* **Connector**: Connects endpoints
* **Service**: Process message through integration patterns
* **Broker**: Transport through queues and topics

In our example:

* Get data from the ERP System --> Connector
* Inbox queue --> Broker
* Perform actions (like log or transform) --> Service
* Outbox queue --> Broker
* Send data to a REST API --> Connector

# User interface

The UI consists of:

1. Flows
2. Broker
3. Settings
4. Administration
5. Account

# Flows

A flow processes messages through various steps. On the flows page all flows are listed. There the flow can be run. 

There are two types of flows:

1. A connector
2. A service

A flow is in the background executed as a [Camel route](https://camel.apache.org/manual/routes.html), so why is it called a flow? There are two reasons for this:

1. A Camel route supports all kind of integration patterns. So a flow is always a route, but not the other way around. It's a simplification of a route. For Assimbly we decide explicitly not to support all integration patterns, you need some kind of ESB or dataflow system for that functionality. We may support a simple filter or transform mechanism if really needed.
2. A Java API (an Assimbly integration) is build on top of the Camel implementation. So if needed one can implement another Integration framework like Spring Integration or create an own implementation. 


## Connector

A connector flow connects endpoints. Its starts at the _from endpoint_ and ends at the _to endpoint_. If something goes wrong the message is send to an _error endpoint_. The error endpoint is obligatory, so the message can always be delivered.

On the Connector page you can configure and manage connector flows. These connector flows are a bridge between various [Apache Camel Components](https://camel.apache.org/components/latest/). 

[More info on Connectors](https://github.com/assimbly/gateway/wiki/Connector)

## Service (from 3.7.0)

A service flow processes data message. It's typically a service you can find on an Enterprise Service Bus. It basically is a collection of Camel routes.

On the Service page you can configure and manage connector flows. These service flows perform all kind of [enterprise integration patterns](https://camel.apache.org/components/3.15.x/eips/enterprise-integration-patterns.html). 

[More info on Service](https://github.com/assimbly/gateway/wiki/Service)

# Broker

On the broker page you can configure and manage an embedded [ActiveMQ](https://activemq.apache.org/) broker. Both [ActiveMQ Classic](https://activemq.apache.org/components/classic/) (v5) and [ActiveMQ Artemis](https://activemq.apache.org/components/artemis/) are supported.

The default broker is ActiveMQ Artemis, but this can be switched in the GUI.

[More info on Broker](https://github.com/assimbly/gateway/wiki/Broker)

# Settings

Settings are configuration that can be used generally.

## Gateway

In Assimbly a gateway is a connector or broker gateway. 

The connector flows are moving messages between endpoints. Basicly Assimbly is a message gateway with the following characteristics:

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

* HTTPS
* SFTP/FTPS
* IMAPS
* SMTPS 
* KAFKA
* NETTY / NETTY-HTTP
* VERTX-HTTP

You can add certifcates through:

Settings --> Certificates

Certificates in the certificate store are automatically detected by a flow. You can specifically choose to only use the keystore or truststore by adding the "SSLContextParameter" option to a flow with the value #keystore or #truststore.

[More info on Security (TLS)](https://github.com/assimbly/gateway/wiki/TLS-Certificates)


# Administration

Administration contains pages to administer Assimbly

1.  **User Management** Add, Edit or Delete users. User have either admin rights (manage and configure flows) or user rights (only manage flows).
2.  **Metrics** Application metrics like CPU, Memory and number of threads.
3.  **Health** Health endpoint like DiskSpace. Also available as REST Endpoint.
4.  **Configuration** The application configuration (application.yml). This can be overwritten on startup.
5.  **Maintenance** At the maintenance page you set a flow into maintenance mode. Choose the time the flows are paused. When the timer is finished the flows are automatically started again.
6.  **Audits** Audit log of login of users.
7.  **Logs** Application log of each class.
8.  **Log viewer** Shows the last lines of the log file.
9.  **API** All REST API endpoints.
10. **Database** Database client (not in production mode).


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

