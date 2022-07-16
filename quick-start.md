# Quick start

Welcome to the quick start guide. 

The goal of this guide is to run Assimbly gateway and create your first flow!

## Prerequisites

### Download

Get the latest [Assimbly release](https://github.com/assimbly/gateway/releases).

### Java

The standalone version only needs [Java](https://adoptium.net/) (Version 11). The version of a Java can be checked with the command: 

`java -version`

If you see something like:

```
openjdk version "11.0.9.1" 2020-11-04
OpenJDK Runtime Environment AdoptOpenJDK (build 11.0.9.1+1)
OpenJDK 64-Bit Server VM AdoptOpenJDK (build 11.0.9.1+1, mixed mode)
```

You are good to go. Otherwise, download Java (OpenJDK) at https://adoptium.net/.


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

```java -Dserver.port=8888 -jar gateway-[version].jar```

When Assimbly is started it prints the url where it's running. The terminal needs to stay open to keep the appliction running.


At the first login you can use username/password: admin/admin


## First flow

After login you can immediately create a new flow. A basic example is to create a connector that picks up files from one directory and drops the files in another directory. 

1. First create three directories on your local computer. For example on Windows:

```
                C:\messages\in
                C:\messages\out
                C:\messages\error
```

or on Linux/Mac:

```
                /messages/in
                /messages/out
                /messages/error
```


In the "in" create a file `test.txt`

2. In Assimbly click on the Actions buttons and "Create connector" in the flows page. Give the flow the name "TestFlow".

3. Create from, to and error endpoints. All you need to do is choose the File component and add the directories in the path field like in the following picture:

![File Component](https://github.com/assimbly/documentation/blob/master/File_Endpoint.JPG)

_Tip: Use the Enter key after filling a path value. Alternative use the context editor (blue pencil button) to change context values._

4. As last step 'Save' the flow. This brings you back to the main page. The new flow should be listed. 

## Run and Test

1. Click on the start button to start the flow. If the flow turns green, the flow is started.

2. Messages in the "in" directory are now picked up by the from endpoint and should appear in the "out" directory. In case anything goes wrong, messages are sent to the error endpoint (In this example the 'C:\messages\error' directory).

## Next step

Now you can discover Assimbly on your own, read the [user guide](https://github.com/assimbly/gateway/wiki/user-guide) or follow one of the [tutorials](https://github.com/assimbly/gateway/wiki/tutorials).
