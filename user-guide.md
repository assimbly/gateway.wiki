# User guide

The userguide explains Assimbly in detail. First part is about installation and logging. Further the guide follows the GUI of Assimbly. This GUI consists of:

1) Main page (Flows)
2) Settings
3) Administration
4) Account

At the end we discuss how to use clients.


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

1) Command Line: When started from command line (with java -jar) you see the log in System.out.
2. File System: The log file of Assimbly is by default created in the user.home directory:

           ${user.home}/.assimbly/%d{yyyy-MM-dd}.assimbly.log

(on Windows for example: C:\Users\username\.assimbly\2019-01-01.assimbly.log). 
3) GUI. It's also possible to view the log within the browser:

          Administration --> Log viewer

[More info](https://github.com/assimbly/gateway/wiki/Logging)

# Connector

On the Connector page you can configure and manage connector flows. These connector flows are a bridge between various [Apache Camel Components](https://camel.apache.org/components/latest/). 

[More info on Connectors](https://github.com/assimbly/gateway/wiki/Connector)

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

