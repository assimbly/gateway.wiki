In this tutorial you learn how to create a service.

## Step 1: Create a service

* On the flows page click on "Actions" button and then "Create Service".
* Give the flow the name: "SimpleRoute".

## Step 2: Configure a route

* On the Steps tab choose "ROUTE" as a step type. Then with the blue button create a new route, this will open an XML Editor.
* Name the route "MoveFiles".
* Add the following XML in the XML Editor:

```xml
<route>
    <from uri="file:C:\messages\in"/>
    <log message="Received a new customer!"/>
    <to uri="file:C:\messages\out"/>
</route>
``` 
* Save the route
* Save the flow

## Step 3: Test the route

* Start the flow on the flows page
* Save the XML below in C:\messages\in

```xml
<names>
    <name>
       <firstname>John</firstname>
       <lastname>Doe</lastname>
    </name>
    <name>
       <firstname>Michael</firstname>
       <lastname>Kay</lastname>
    </name>
    <name>
       <firstname>Jane</firstname>
       <lastname>Smith</lastname>
    </name>
</names>
``` 

Result is the file is moving from the in to the out directory.

-------------

Now you completed this tutorial. You can continue to the [next tutorial](https://github.com/assimbly/gateway/wiki/tutorial-v3-routes-with-split) with an example of more complex route.

