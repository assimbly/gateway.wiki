In the [previous tuturial](https://github.com/assimbly/gateway/wiki/tutorial-simple-route) we create a simple route. In this tutorial you learn how to create multiple routes with queues and a split.

## Step 1: Create the routes

* On the flows page click on "Actions" button and then "Create Routes"
* Give the flow the name: "FlowWithSplit"
* On the Routes tab "Add route" (Green button). This will add another route.
* Now again "Add route". We now have three (unconfigured routes).

![AddRoutes](https://github.com/assimbly/documentation/blob/master/tutorial6/AddRoutes.jpg)


## Step 2: Configure the inbound route

* On the Routes tab create "New route" (Blue button).
* Name the route "InboundXML".
* Add the following XML in the XML Editor:

```xml
<route>
    <from uri="sjms:TestQ1"/>
    <log message="Message received"/>
    <to uri="direct:split"/>
</route>
``` 
* Save the route.


## Step 3: Configure the split route

* On the Routes tab create "New route" (Blue button).
* Name the route "SplitXML"
* Add the following XML in the XML Editor:

```xml
<route>
    <from uri="direct:split"/>
    <split>
        <xpath>//foo/bar</xpath>
        <to uri="direct:outbound"/>
    </split>
</route>
``` 
* Save the route.

## Step 4: Configure the outbound route

* On the Routes tab create "New route" (Blue button). 
* Name the route "OutboundXML"
* Add the following XML in the XML Editor:

```xml
<route>
    <from uri="direct:outbound"/>
    <log message="Outbound XML"/>
    <to uri="direct:outbound"/>
</route>
``` 
* Save the route.

* Save the flow

![AddRoutes](https://github.com/assimbly/documentation/blob/master/tutorial6/AddRoutes.jpg)


## Step 5: Start flow and broker

* Start the flow "FlowWithSplit" on the flows page.
* Go to broker --> Manage (make sure the broker is running).
* If queues "TestQ1" and "TestQ2" do not exist, go to 'Broker --> Queues' page and create the queues.


## Step 6: Test the flow

* Go to broker --> Queues --> TestQ1 --> Send 
* Send the xml:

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

Result are three files on TestQ2 (browse to see the individual messages).

-------------

Now you completed this tutorial. You can continue to the [next tutorial](https://github.com/assimbly/gateway/wiki/route-with-split) with an example of a message queueing flow.

