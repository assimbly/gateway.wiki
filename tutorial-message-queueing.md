In this tutorial you learn how to create a flow with message queueing. We use the flow created in the [Quick Start](https://github.com/assimbly/gateway/wiki/quick-start) again.

## Introduction

Assimbly can connect to several brokers for example to ActiveMQ, RabbitMQ or Kafka. These components all acts as clients. Assimbly also has the option to run [ActiveMQ](https://activemq.apache.org/) embedded in the Gateway. In this way Assimbly hosts the broker.

ActiveMQ  has two types of brokers, namely _Classic_ and _Artemis_. Both variants are supported by Assimbly. Artemis is the default option in Assimbly and the one we use in this tutorial.

## Step 1: Create a broker

* Go to Broker --> Manage.
* Click on "Create Broker".
* Give the broker the name "_TestBroker_".
* Leave all other options default

![CreateBroker](https://github.com/assimbly/documentation/blob/master/tutorials/v4/tutorial3/CreateBroker.JPG)

* Add the following queues to the configuration file. Best to place it at the end of the XML, just above ```</addresses>```.

```xml
           <address name="TestQ1">
              <anycast>
                 <queue name="TestQ1"/>
              </anycast>
           </address>
           <address name="TestQ2">
              <anycast>
                 <queue name="TestQ2"/>
              </anycast>
           </address>           
```

* Save the broker.
* Start the broker. Like a flow the broker is started when it turns green.

_Tip: Click on the ActiveMQ or Assimbly logo to go to the online documentation._

## Step 2: Clone flow

* Go to the flows page.
* Like in tutorial1 clone the 'TestFlow'.

![CloneFlow](https://github.com/assimbly/documentation/blob/master/tutorials/v4/tutorial1/CloneFlow.jpg)

## Step 3: Configure the flow

* Give the flow the name '_Queues_'.
* Change the component of the _Source_ step to "_sjms_".
* Change the path to "_TestQ1_".

![SJMSEndpoint](https://github.com/assimbly/documentation/blob/master/tutorials/v4/tutorial3/SJMSEndpoint.jpg)

Now create a new connection:

* Click on the 'Add' button and choose 'Connection'.
* Click on the '+' button of Connection.
* Give the connection the name 'EmbeddedBroker'.
	* URL=tcp://localhost:61616 
	* Username=admin
	* Password=admin
* Choose as JMS Provider: "ActiveMQ Artemis".
* Save the connection

The username/password are the default one. You can change them when editing the broker file.

![CreateService](https://github.com/assimbly/documentation/blob/master/tutorials/v4/tutorial3/CreateService.JPG)

* Change the component of the _SINK_ step to "_sjms_".
* Change the path to "_TestQ2_".
* Add the same connection: "_EmbeddedBroker_" (This is selectable of add the connection).

After the changes you can save the flow

## Step 4: Test the broker and flow

* Start the flow "Queues".
* Go to Broker --> Queues.
* Choose the action "Send" on queue "TestQ1".
* Paste the following XML into the body:

```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:tem="http://tempuri.org/">
   <soapenv:Header/>
   <soapenv:Body>
      <tem:Add>
         <tem:intA>2</tem:intA>
         <tem:intB>2</tem:intB>
      </tem:Add>
   </soapenv:Body>
</soapenv:Envelope>
```

* Choose Actions "Send and Return".

![SendMessage](https://github.com/assimbly/documentation/blob/master/tutorials/v4/tutorial3/SendMessageToQueue.JPG)

As a result the messages will be moved from "TestQ1" to "TestQ2". You can browse the "TestQ2" to see the content.

Sending messages from one queue to another queue is not a common use case. Most use cases will have a queue or topic as endpoint while the other endpoint has another protocol, like JBDC, FILE and so on. The broker will then act as a buffer and transport layer.

-------------

Now you completed this tutorial. You can continue to the [next tutorial](https://github.com/assimbly/gateway/wiki/tutorial-scheduled-rest-call) with an example of calling a REST API.
