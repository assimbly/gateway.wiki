In this tutorial you learn how to create a flow with message queueing. We use the flow created in the [Quick Start](https://github.com/assimbly/gateway/wiki/quick-start) again.

## Step 1: Create a broker

Assimbly can connect to several brokers for example ActiveMQ, RabbitMQ, AmazonMQ and Kafka.The components all acts as clients for the broker. Assimbly also has the option to run ActiveMQ embedded in the gateway. Currently ActiveMQ has two variants, namely Classic and Artemis. When Artemis reaches same functionality as classic it will replace it. Both variants are supported by Assimbly. Artemis is the default.

Mostly the embedded broker is used for testing purposing, while using separatly production setup of the broker. Both brokers also have commercial variants like AmazonMQ (Managed ActiveMQ Classic) and AMQ (Red Hat version of ActiveMQ Artemis). In this tutorial we use Artemis.

* Go to Settings --> Broker
* Click on "+ Create Broker"

Note: Click on the ActiveMQ or Assimbly to get to more documentation.

* Give the broker the name "MyBroker"
* Leave all other options default
* Save the broker
* Start the broker. Like a flow the broker is running when green.


## Step 2: Clone flow

* Go to the flows page
* Like in tutorial1 clone the 'TestFlow'.

![CloneFlow](https://github.com/assimbly/documentation/blob/master/tutorial1/CloneFlow.jpg)

## Step 3: Configure the flow

* Give the flow the name 'tutorial3'.
* Change the URI scheme of the _From endpoint_ to SJMS and the URI context to "TestQ1"

![SetHTTPEndpoint](https://github.com/assimbly/documentation/blob/master/tutorial2/SetHTTPEndpoint.JPG)

Notice that the from endpoint stays red. This because a service is need.

Now create a new service:

* Click on the '+' button of Service
* Give the service the name 'EmbeddedBroker'
** URL=tcp://localhost:61616 
** Username=myUsername
** Password=myPassword
* Save the service

The username/password are the default one. You can change them when editing the broker file.


![CreateReplyHeader](https://github.com/assimbly/documentation/blob/master/tutorial2/CreateReplyHeader.JPG)

* Change the URI scheme of the _To endpoint_ to SJMS and the URI context to "TestQ2"
* Select the same server "Embdedded"

After the changes you can save the flow

## Step 3: Test the flow

* Create a file "calculatie.xml" (you can reuse the one of tutorial2). The file should have to following content:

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


* Start the flow 'tutorial3'

You should now see the reply message in "C:\messages\reply". In the file you get the answer of the calculation (In case you didn't know already :))

### Explanation on Request/Reply

-------------

Now you completed this tutorial. 
