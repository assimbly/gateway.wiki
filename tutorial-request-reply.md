In this tutorial you learn how to create a request/reply flow. We start with the flow created in the [Quick Start](https://github.com/assimbly/gateway/wiki/quick-start).

## Step 1: Clone flow

* Like in tutorial1 clone the 'TestFlow'.

![CloneFlow](https://github.com/assimbly/documentation/blob/master/tutorial1/CloneFlow.jpg)

## Step 2: Configure the flow

* Give the flow the name 'tutorial2'.
* Change the URI scheme of the _To endpoint_ to HTTP and the URI context to "www.dneonline.com/calculator.asmx"
* Set the URI option "httpMethod" to "POST"

![SetHTTPEndpoint](https://github.com/assimbly/documentation/blob/master/tutorial2/SetHTTPEndpoint.JPG)

Now create a new header:

* Click on the '+' button of Header
* Give the header the name 'Reply'
* Make two key/value pairs:

  Key: ReplyTo
  Value: file://C:/messages/reply

  Key: 'Content-Type'
  Value: 'text/xml'
* Save the header

![CreateReplyHeader](https://github.com/assimbly/documentation/blob/master/tutorial2/CreateReplyHeader.JPG)

After the changes you can save the flow

## Step 3: Test the flow

* Create a file "calculator.xml". The file should have to following content:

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
* Start the flow 'tutorial2'
* Put the file "calculator.xml" in the directory: "C:\messages\in"

You should now see the reply message in "C:\messages\reply". In the file you get the answer of the calculation (In case you didn't know already :))

### Explanation on Request/Reply

By default a flow is one way (InOnly) so nothing is done with any reply. By setting the "ReplyTo" header you can send it to any endpoint. When you need another flow to use the reply then you can only need to set a name as value. For example 'myReply'. Then you can use in another FROM endpoint with the following URI: VM:myReply.

Note: The JMS component has it own option "exchangePattern=InOut" to set the replyto.

-------------

Now you completed this tutorial. You can continue to the [next tutorial](https://github.com/assimbly/gateway/wiki/tutorial-message-queueing) with an example of a message queueing flow.

