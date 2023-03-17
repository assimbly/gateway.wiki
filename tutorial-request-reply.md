In this tutorial you learn how to create a request/reply flow. 

We start with the flow created in the [Quick Start](https://github.com/assimbly/gateway/wiki/quick-start).

## Step 1: Clone flow

* Like in tutorial1 clone the 'TestFlow'.

![CloneFlow](https://github.com/assimbly/documentation/blob/master/tutorials/v4/tutorial1/CloneFlow.jpg)

## Step 2: Configure the flow

* Give the flow the name "Calculator".
* Choose "Add" --> "Action." from the _Source_ step.
* Set the component of the _Action_ to "setheader".
* Set the path to "Content-Type".
* Add the option: value : 'text/xml.

![SetHeaderEndpoint](https://github.com/assimbly/documentation/blob/master/tutorials/v4/tutorial2/SetHeaderEndpoint.JPG)

* Choose "Add" --> "Action." from the already configured _Action_.
* Set the component of the _Action_ to "http".
* Set the path to "www.dneonline.com/calculator.asmx".
* Set the URI option _Http Method_ to "POST".

![HTTPEndpoint](https://github.com/assimbly/documentation/blob/master/tutorials/v4/tutorial2/HTTPEndpoint.JPG)

After the changes you can save the flow.

## Step 3: Test the flow

* Create a file "calculator.xml". The file should have the following content:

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

* Save the file "calculator.xml" in the directory: "C:\messages\in".
* Start the flow 'Calculator'.

You should now see the reply message in "C:\messages\out". In the file you get the answer of the calculation (In case you didn't know already :))

-------------

Now you completed this tutorial. You can continue to the [next tutorial](https://github.com/assimbly/gateway/wiki/tutorial-message-queueing) with an example of message queueing.

