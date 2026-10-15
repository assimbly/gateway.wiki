In this tutorial you learn how to create a request/reply flow calling a REST API through a scheduler. We want to get the information
of this URL:

http://httpbin.org/get

## Step 1: Clone flow

We start with the flow created in the [Quick Start](https://github.com/assimbly/gateway/wiki/quick-start).

* Like in tutorial1 clone the 'TestFlow'.

![CloneFlow](https://github.com/assimbly/documentation/blob/master/tutorials/v5/tutorial1/CloneFlow.jpg)

## Step 2: Configure the flow

* Give the flow the name 'REST'.
* Set the component of the _SOURCE_ step to "_scheduler_".
* Set the path to "foo". (foo is the name of the scheduler, but it can be any name).
* Set the URI option "Delay" to "60000".

This means the connector will run every 60 seconds. Triggering the _Source_ step.

![SchedulerEndpoint](https://github.com/assimbly/documentation/blob/master/tutorials/v5/tutorial4/SchedulerEndpoint2.JPG)

* Choose _Add_ --> _Action_ from the _Source_ step.
* Set the component of the _ACTION_ step to "_rest_".
* Set the path to "_/get_".
* Set the option "_Method_" to "_get_".
* Set the option "_Host_" to "_http://httpbin.org_".

![RestEndpoint](https://github.com/assimbly/documentation/blob/master/tutorials/v5/tutorial4/RESTEndpoint.JPG)

After the changes you can save the flow.

## Step 3: Test the flow

* Start the flow 'REST'
* Check the folder "C:/messages/out" (after 60 seconds a file with content should appear on disk)

_Tip: Check the log file to see what's happening on the background. Administration --> Log viewer._

[More on logs files](https://github.com/assimbly/gateway/wiki/Logging).


### Explanation on the GET Step

GET, POST or PUT actions can be used to host a REST endpoint (as a server) or call a REST Endpoint (as a client). More info you can find on the [REST Component](https://github.com/assimbly/gateway/wiki/component-rest) page.


-------------

[next tutorial](https://github.com/assimbly/gateway/wiki/tutorial-simple-route) to create a simple Camel route.