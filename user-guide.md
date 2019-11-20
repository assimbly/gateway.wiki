# User guide

## Quick start

_Prerequisites_:

The standalone version only needs Java (JRE). 

* [Java](http://www.oracle.com/technetwork/java/javase/downloads/index.html) 8 (Java 11 isn't supported)

The version of a Java can be checked with the command: java -version

For the optional MySQL version you need to have an instance of MySQL running with a schema 'gateway'.

* [MySql](https://dev.mysql.com/downloads/installer/) (optional)

_Download_:

* Get the latest [release](https://github.com/assimbly/gateway/releases)

_Run_:

* Open a terminal
* CD naar gateway-[version].jar (for example cd C:\users\user\Download)
* Start the application:

`java -jar gateway-[version].jar`

_Result_:

After start you should see something like this:

![FirstStart](https://github.com/assimbly/documentation/blob/master/Terminal_Start.JPG)

The gateway can be reached at the following URL:

[http://localhost:8080](http://localhost:8080)

To use another port: 

* java -Dserver.port=8888 -jar gateway-[version].jar


When Assimbly is started it prints the url where it's running. The terminal needs to stay open to keep the appliction running and to check the log.

Assimbly can also be started by double-clicking the jar file. To use double-clicking the JAVA_HOME environment variable must be set. If you cannot double-click the jar file, you may try [jarfix](https://johann.loefflmann.net/de/software/jarfix/index.html#Download). 

When starting Assimbly by double-click the logs can only be viewed from the  file system (i.e. tail -f) or the GUI. See [logging](#logging).

### Using Window Services

Assimbly can also be installed as a Windows Service. See [How to install as a Windows Service](#How-to-install-the-gateway-as-a-Windows-Service).

### Using Docker

Assimbly can also be started from Docker:

docker run --name assimbly -p 8080:8080 skin27/assimbly:latest

When started, the gateway can be reached at the following URL:

[http://localhost:8080](http://localhost:8080)

[More info](https://github.com/assimbly/gateway/wiki/Docker)


## First login

On first login you can use username/password: admin/admin

After login the main page "flows" opens. On first login a Gateway with the name "default" is created. This is a gateway of the type "Adapter". A Gateway can be of three types:

1. adapter type
2. broker type
3. artemis type

In the [manual](#manual) paragraph the gateway types and its fields are explained in more detail. 


## First flow

After login you can immediately create a new flow by clicking on "Create flow". 

A flow sends messages between two endpoints. Most basic (Hello World like) example is to create a flow that picks up files from one directory and drops the files in another directory. 

1. First create three directories on your local computer. For example

                C:\messages\in
                C:\messages\out
                C:\messages\error

In the "C:\messages\in" create a file test.txt

2. In Assimbly click on "Create flow" in the flows page. Give the flow the name "TestFlow" and leave all general options empty.
3. Create from, to and error endpoints. All you need to do is choose the File component and put the directories in the URI field like in the following picture:

![File Component](https://github.com/assimbly/documentation/blob/master/File_Endpoint.JPG)

4) As last step 'Save' the flow. This brings you back to the main page. The new flow should be listed. 

5) Click on the start button to start the flow. Messages in the "C:\messages\in" are picked up by the from endpoint and should appear in the out directory. In case anything goes wrong, messages are sent to the error endpoint (In this example the 'C:\messages\error' directory)


# Manual

The sections below explain Assimbly in detail.

## Gateway

Assimbly gateway is message gateway with the following characteristics:

1. Link: it's a link between endpoints, allow them to share information and bypass certain protocols.
2. Portal: it's a point of access.
3. Message: Messages are central. Messages mostly have a payload (for example a XML) and some headers.

Assimbly gateway tries to fulfill these characteristics as it acts as a portal for one or more endpoints. These endpoints are for example an application, a broker or a location. Endpoints that are linked together form a flow. Between the endpoint messages are _flowing_. 

_A gateway has the following fields:_

* **Name** The name of the gateway.

Choose here the name where the gateway acts like a portal for. For example the name of an application. However, you're free to give it any name you like. This name is displayed on the flows page.

* **Type** Currently you can choose between two types of gateways:

    1. Adapter
    2. Broker (ActiveMQ Classic)
    3. Artemis (ActiveMQ Artemis)

In the first option Assimbly flows acts as an adapter between two points. Assimbly is thus a gateway to an external resource. For example a remote SFTP server or a remote broker.

In the second and third option an embedded ActiveMQ broker is started when the gateway starts. Assimbly is then a gateway for an internal resource.

[More info on brokers](https://github.com/assimbly/gateway/wiki/Brokers)


* **Environment** The name of your environment. This is mostly how the environment at this stage is called, like _test1_. If you don't have a name, make the name the same as the stage.

* **Stage** The stage of the environment in a DTAP street: _development_, _test_, _acceptance_, _production_.
* **Default endpoint** Here you can choose the default components for from (source), to (destination) and error. For example when you want to use SFTP as a gateway, you can choose that component. 

In case you don't know, just choose "FILE". The component can always be changed during configuration of a flow.


## What is a flow?

A flow moves data messages between endpoints. Its starts at the _from endpoint_ and ends at the _to endpoint_. There can be multiple _to endpoints_ as destination. If something goes wrong the message is send to an _error endpoint_. This endpoint is obligatory, so the message can always be delivered.

A flow is in the background executed as a Camel route, so why is it call a flow? There are two reasons for this:

1. A Camel route supports all kind of integration patterns. So a flow is always a route, but not the other way around. It's a simplification of a route. For Assimbly we decide explicitly not to support all integration patterns, you need some kind of ESB or dataflow system for that functionality. We may support a simple filter or transform mechanism if really needed.
2. A Java API (Assimbly connector) is build on top of the Camel implementation. So if needed one can implement another Integration framework like Spring Integration or create an own implementation. 
   

## Creating a flow

There are four ways to create a new flow:

**1) Wizard**

The default way to create a new flow is to use the wizard. 

* On the main page click the button "Create new flow"
* Give the flow a name and choose autostart (if autostart is true the flow starts when the gateway starts).
* Fill in the From endpoint. For the source you need to choose component and URI. Use the question mark to get help and suggestions. The service is only available for some endpoints, for example to create a connection. Headers are always available.
* Fill in the To endpoint. This works the same as for the from endpoint. To only difference as that you can add more endpoints (maximum is 3).
* Fill in the Error endpoint. This works the same as for the from and to endpoint. The error endpoint is the destination if something goes wrong.
* Save the flow.

**2) Import from Gateway settings**

Under settings --> gateway there is an import button where a XML configuration can be imported.

**3) Clone**

When clicking on the name of flow in the main page you get a view of the flow configuration. When clicking on the "Clone" button the wizard opens with this configuration. There you can change every part of the configuration (for example giving the flow a new name) and save the configuration. 

**4) REST API**

The REST API can be called. For this four resources need to be called, namely: flow, from endpoint, to endpoint and error endpoint.

## Running a flow

A flow have 5 basic actions:

* Start
* Stop
* Pause
* Resume
* Restart

From the main page the actions which are available have active buttons. When you start a flow you can see the status of flow change from inactive to active. In case of an error the status button gets red. You can hover the status button to get more info. 

## endpoints

An endpoint is source or destination of a flow. An Assimbly endpoint consist of three parts:

1. URI 

With an URI (Uniform Resource Identifier) an endpoint can be configured. The URI is set up the same way as in Camel:

* scheme: To identify the component
* context: To set the source or destination
* options: Options for the component

For example in Camel you can have to following URI:

file:/pathToDirectory?directoryMustExist=true

In Assimbly you select the scheme "file" then "/pathToDirectory" thereafter. Below you choose options if needed.
    

2. Headers

Message headers are properties that can be added to messages. Basicly it's a set of key/value pairs. 

A header key is just a name. 
The header value can be set as:

    1) Constant: A fixed value
    2) XPATH: The is retrieved from the body of a XML message with help of a xpath expression.
    3) Simple: Using a [Simple](https://camel.apache.org/simple.html) expression to fill the header value.

The output of the body is by default a text message. By adding the header key "convertBodyTo" with the value "bytes" the output will be a bytes message (byte[]).

When the message header is set on the "From" endpoint the headers will be set for all destinations. When the header is sent on a "To" endpoint, the message header is set for this specific endpoint.

3. Services

Services can be used by endpoints for example to set up connection to a remote database or broker. For these endoints the service is required, otherwise the service field is diabled

## environment variables

Environment variables are placeholders for a specific environment. For example on the testserver there is a variable:

 key: connection
 value: testserver:8080

Now in the flow configuration (or service/headers) you can use the key as variable: ${connection}. This variable will be replaced by the value _testserver:8080_ during start of the flow. You can export the configuration of test and import it in the production environment where you have the same key, but a different value:

 key: connection
 value: prodserver:8090

## maintenance

At the maintenance page you set a flow into maintenance mode. Choose the time the flows are paused. When the timer is finished the flows are automatically started again.

# Export/Import

The configuration of Assimbly is stored in a database. It's possible to export/import this configuration as XML. This can also be used for backup (for example when upgrading) or put the configuration to another stage (for example from DEVELOPMENT to TEST).

## Export

* Go to: Settings --> Gateway. Use the export button to export the complete gateway configuration.
* From main screen. Click on Edit button of Flow. On the flow edit page use the export button to export a specific flow.

## Import

* * Go to: Settings --> Gateway. Use the import button to import the gateway or flow configuration.
 

# Logging

There are three ways to get logging of Assimbly

1) Command Line: When started from command line (with java -jar) you see the log in System.out.
2) File System: The log file of Assimbly is created in the user.home directory:

           ${user.home}/.assimbly/%d{yyyy-MM-dd}.assimbly.log

(on Windows for example: C:\Users\username\.assimbly\2019-01-01.assimbly.log). 

3) GUI. The log is also directly reachable from the browser:

          Administration --> Log viewer

# Security

Assimbly has SLL/TLS support build-in. This can be used by several components like SFTP/FTPS or HTTPS4. In most cases nothing has to be done in the flow and certificates can be centrally managed:

[How to work with TLS Certificates?](https://github.com/assimbly/gateway/wiki/TLS-Certificates)

# How to install the gateway as a Windows Service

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
alternatively you can use [nssm](https://nssm.cc/) to install as a service.

5) Open CMD as administrator and cd to the gateway directory then use following command:
   
         gateway.exe install

# REST Client

Assimbly has an extensive REST API. This means that all functionality in the GUI can also be call from any REST client. More information can be found:

[How to call Assimbly from an external REST client?](https://github.com/assimbly/gateway/wiki/REST-Clients)

# Hawtio

[Hawtio](https://hawt.io/) is a web console to monitor and manage Java applications.

Usage:

* Download the latest app [release](https://github.com/hawtio/hawtio/releases)
* Start Hawtio: java -jar hawtio-app-2.X.X.jar --port 8090
* Connect to Assimbly for example: http://localhost:8080/management/jolokia

