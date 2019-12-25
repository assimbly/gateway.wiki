# Quick start

## Prerequisites

The standalone version only needs Java (JRE). 

* [Java](http://www.oracle.com/technetwork/java/javase/downloads/index.html) 8 (Java 11 isn't supported)

The version of a Java can be checked with the command: java -version

For the optional MySQL version you need to have an instance of MySQL running with a schema 'gateway'.

* [MySql](https://dev.mysql.com/downloads/installer/) (optional)

_Download_:

* Get the latest [release](https://github.com/assimbly/gateway/releases)

## Run Assimbly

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