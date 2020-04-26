In this tutorial you learn how to create a flow with message queueing. We use the flow created in the [Quick Start](https://github.com/assimbly/gateway/wiki/quick-start) again.

## Step 1: Create a broker


## Step 2: Clone flow

* Like in tutorial1 clone the 'TestFlow'.

![CloneFlow](https://github.com/assimbly/documentation/blob/master/tutorial1/CloneFlow.jpg)

## Step 2: Configure the flow

* Give the flow the name 'tutorial3'.
* Change the URI scheme of the _From endpoint_ to SJMS and the URI context to "TestQ1"

![SetHTTPEndpoint](https://github.com/assimbly/documentation/blob/master/tutorial2/SetHTTPEndpoint.JPG)

Now create a new service:

* Click on the '+' button of Service
* Give the header the name 'LocalBroker'
* Save the service

![CreateReplyHeader](https://github.com/assimbly/documentation/blob/master/tutorial2/CreateReplyHeader.JPG)

* Change the URI scheme of the _From endpoint_ to SJMS and the URI context to "TestQ2"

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
