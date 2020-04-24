# Quick start

Welcome to the quick start guide. Aim is to get Assimbly running and create your first flow!

## Prerequisites

### Download

Get the latest [release](https://github.com/assimbly/gateway/releases).

### Java

The standalone version only needs [Java](http://www.oracle.com/technetwork/java/javase/downloads/index.html). Version 8 or 11 are recommended. The version of a Java can be checked with the command: 

`java -version`

If you see something like

```
java version "1.8.0_51"
Java(TM) SE Runtime Environment (build 1.8.0_51-b16)
Java HotSpot(TM) 64-Bit Server VM (build 25.51-b03, mixed mode)
```

you are good to go. Otherwise, download the Java Runtime Environment at http://java.com/

#### MySQL (Optional)

For [MySql](https://dev.mysql.com/downloads/installer/) as a database you need to have an instance of MySQL running with a schema 'gateway'.

## Run Assimbly

* Open a terminal.
* CD to the directory which contains "gateway-[version].jar" (for example: cd C:\users\user\Download).
* Start the application:

`java -jar gateway-[version].jar`

_Result_:

After start you should see something like this:

![FirstStart](https://github.com/assimbly/documentation/blob/master/Terminal_Start.JPG)

The gateway can be reached at the following URL:

[http://localhost:8080](http://localhost:8080)

To use another port: 

* java -Dserver.port=8888 -jar gateway-[version].jar


When Assimbly is started it prints the url where it's running. The terminal needs to stay open to keep the appliction running.

Assimbly can also be started by double-clicking the jar file. To use double-clicking the JAVA_HOME environment variable must be set. If you cannot double-click the jar file, you may try [jarfix](https://johann.loefflmann.net/de/software/jarfix/index.html#Download). 
When starting Assimbly by double-click the logs can only be viewed from the  file system (i.e. tail -f) or the GUI.


## First login

On first login you can use the username/password: admin/admin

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

## Next step

Now you can discover Assimbly on your own, read the [user guide](https://github.com/assimbly/gateway/wiki/user-guide) or following one of the [tutorials](https://github.com/assimbly/gateway/wiki/tutorials).
