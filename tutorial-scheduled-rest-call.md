In this tutorial you learn how to create a request/reply flow calling a REST API through a scheduler. We start with the flow created in the [Quick Start](https://github.com/assimbly/gateway/wiki/quick-start).

## Step 1: Clone flow

* Like in tutorial1 clone the 'TestFlow'.

![CloneFlow](https://github.com/assimbly/documentation/blob/master/tutorial1/CloneFlow.jpg)

## Step 2: Configure the flow

* Give the flow the name 'tutorial5'.
* Change the URI scheme of the _From endpoint_ to Scheduler and the URI context to "foo"
* Set the URI option "Delay" to "60000"

This means the connector will run every 60 seconds. Triggering the _To endpoint_.

![SetSchedulerEndpoint](https://github.com/assimbly/documentation/blob/master/tutorial5/SetSchedulerEndpoint.JPG)

* Set the URI scheme of the _To endpoint_ to REST and the URI context to "get:api/v1/employees"

      Tip: Use the Enter key after filling a context value. Alternative use the context editor (blue pencil button) to change context values.
* Set the URI option "Host" to "http://dummy.restapiexample.com"

![SetRestEndpoint](https://github.com/assimbly/documentation/blob/master/tutorial5/SetRESTEndpoint.JPG)

As a last step we add a Response endpoint:

* Click in the To endpoint "Add Reponse Endpoint"
* Set the URI scheme of the _Response endpoint_ to FILE and the URI context to "C:\test1"

![SetFileEndpoint](https://github.com/assimbly/documentation/blob/master/tutorial5/SetFileEndpoint.JPG)

After the changes you can save the flow.

## Step 3: Test the flow

* Start the flow 'tutorial5'
* Check the folder "C:\test1" (after 60 seconds a file with content should appear on disk)

      Tip: Check the log file to see what's happing on the background. Administration --> Log viewer. 

[More on logs files](https://github.com/assimbly/gateway/wiki/Logging).


### Explanation on REST

The REST Component can be used to host a REST endpoint (as a server) or call a REST Endpoint (as a client). More info you can find on the [REST Component](https://github.com/assimbly/gateway/wiki/component-rest) page.


-------------

[next tutorial](https://github.com/assimbly/gateway/wiki/tutorial-simple-route) with an example of a simple route.