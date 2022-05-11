# Alternative ways to run a flow

In all the other tuturials we were creating and running flows through the web interface. There other ways to run flows for example:

1. API
2. Deploy Directory


## Step 1: Export a flow

It's possible to create flow as XML with a text editor. It's easier however to export of flow configured with the GUI:

* On the flows page export a flow previous created.

Note: All flows (the Gateway) or single Flows can also be exported at the Administration --> Deployment page.

## Step 2: Configure it with API

* Go to Administration --> API

This opens the API documentation (Swagger). 

* Open the endpoint "/api/integration/{integrationId}/setflowconfiguration/{flowId}" in flow-configurer-resource.
* Click on "Try it out"
* In the body add the export flow.
* Make sure you file in the gatewayid and flowid (from the exported XML).
* Execute.


## Step 3: Run the route

* Open the endpoint "/api/integration/{integrationId}/flow/start/{flowId}" in flow-configurer-resource.
* Click on "Try it out".
* Make sure you file in the gatewayid and flowid (from the exported XML).
* Execute.

## Step 4: Run the route from the deploy directory

* Now stop the flow
* Open a file explorer and go to directory

/home/.assimbly/deploy

* Past the export flow into this directory

Result is running (you can check the log file in your terminal or from the gui (administration --> Log viewer)


Note: All actions that can be done through the user interface can also be done through API (for example with a [rest client]((https://github.com/assimbly/gateway/wiki/REST-Clients)))

-------------

Now you completed this tutorial. You can continue to the [next tutorial](https://github.com/assimbly/gateway/wiki/tutorial-routes-with-split) with an example of more complex route.

