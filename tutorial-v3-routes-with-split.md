In the [previous tuturial](https://github.com/assimbly/gateway/wiki/tutorial-v3-simple-route) we created a simple route. In this tutorial you learn how to create multiple routes with queues and a split.

## Step 1: Create the routes

* On the flows page click on the "Actions" button and choose "Create Service".
* Give the flow the name: "FlowWithSplit".
* On the Steps tab there is one step available by default. Add another by clicking on "Add" (Green button). 
* Again click on "Add". 

We now have three (unconfigured routes):

![AddRoutes](https://github.com/assimbly/documentation/blob/master/tutorials/v3/tutorial6/AddRoutes.JPG)


## Step 2: Configure the inbound route

* On the first step, choose route is type and create a "New route" (Blue button).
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

* On the Routes tab create a "New route" (Blue button).
* Name the route "SplitXML".
* Add the following XML in the XML Editor:

```xml
<route>
    <from uri="direct:split"/>
    <split>
        <xpath>//names/name</xpath>
        <to uri="direct:outbound"/>
    </split>
</route>
``` 
* Save the route.

## Step 4: Configure the outbound route

* On the Routes tab create a "New route" (Blue button). 
* Name the route "OutboundXML".
* Add the following XML in the XML Editor:

```xml
<route>
    <from uri="direct:outbound"/>
    <log message="Outbound XML"/>
    <to uri="sjms:TestQ2"/>
</route>
``` 
* Save the route.


* Select connection "EmbeddedBroker"

![ConfiguredRoutes](https://github.com/assimbly/documentation/blob/master/tutorials/v3/tutorial6/ConfiguredRoutes.JPG)

## Step 6: Connection

* Add another step and choose 'connection' as type.
* Select connection "EmbeddedBroker". 

_Note: The connection was created in an earlier tutorial. Check this tutorial on [message queueing](https://github.com/assimbly/gateway/wiki/tutorial-message-queueing) if the route isn't available._


* Save the flow.


## Step 7: Start flow and broker

* Make sure the broker is running (Go to Broker --> Manage to check if the broker is started).
* Start the flow "FlowWithSplit" on the Flows manage page.

_Note: Queues are automatically generated. However you can also go to the 'Broker --> Queues' page and create the queues manually._


## Step 6: Test the flow

* Go to Broker --> Queues --> TestQ1 --> Send.
* Paste the following XML: 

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

![SendMessage](https://github.com/assimbly/documentation/blob/master/tutorial6/SendMessage.JPG)

* Send the xml (Actions --> Send and Return).

Result are three files on TestQ2 (The Queues page is refreshed every 5 seconds). Browse the queue to see the individual messages.

![BrowseMessages](https://github.com/assimbly/documentation/blob/master/tutorial6/BrowseMessages.JPG)


-------------

You can continue to the [next tutorial](https://github.com/assimbly/gateway/wiki/tutorial-v3-alternative-ways-running-flows) to find out how to run flows in alternative ways (outside using the user interface which we done so far).

