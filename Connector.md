# Connector

## What is a flow?

A flow moves data messages between endpoints. Its starts at the _from endpoint_ and ends at the _to endpoint_. There can be multiple _to endpoints_ as destination. If something goes wrong the message is send to an _error endpoint_. This endpoint is obligatory, so the message can always be delivered.

A flow is in the background executed as a Camel route, so why is it call a flow? There are two reasons for this:

1. A Camel route supports all kind of integration patterns. So a flow is always a route, but not the other way around. It's a simplification of a route. For Assimbly we decide explicitly not to support all integration patterns, you need some kind of ESB or dataflow system for that functionality. We may support a simple filter or transform mechanism if really needed.
2. A Java API (Assimbly connector) is build on top of the Camel implementation. So if needed one can implement another Integration framework like Spring Integration or create an own implementation. 
   

## Creating a flow

There are four ways to create a new flow:

**1) GUI**

The default way to create a new flow is to use the gui. 

* On the main page (flows) click the button "Create flow"
* Give the flow a name.
* There are various generic flow setting, that are explained in the 'i' (info)
* **From endpoint**: For the source you need to choose component and URI. Use the question mark to get help and suggestions. The service is only available for some endpoints, for example to create a connection. Headers are always available. (maximum is 3)
* **To endpoint**: Configuration works the same as for the from endpoint.
* **Response endpoint**: Configuration works the same as for the from endpoint. Resonse Endpoint is attached to a specific To endpoint.
* **Error endpoint**: This works the same as for the from and to endpoint. The error endpoint is the destination if something goes wrong.
* Save the flow.

**2) Import from Gateway settings**

Under settings --> gateway there is an import button where a XML configuration can be imported.

**3) Clone**

When clicking on the name of flow in the main page you get a view of the flow configuration. When clicking on the "Clone" button the wizard opens with this configuration. There you can change every part of the configuration (for example giving the flow a new name) and save the configuration. 

**4) REST API**

The REST API can be called. For this four resources need to be called, namely: flow, from endpoint, to endpoint and error endpoint.


## Endpoints

An endpoint is source or destination of a flow. An Assimbly endpoint consists of three parts:

1. URI
2. [Header](https://github.com/assimbly/gateway/wiki/Headers)
3. [Service](https://github.com/assimbly/gateway/wiki/Services)

### URI

With an URI (Uniform Resource Identifier) an endpoint can be configured. The URI is set up the same way as in Camel:

scheme://context?options

* scheme: To identify the component
* context: To set the source or destination
* options: Options for the component

For example in Camel you can have to following URI:

file:/pathToDirectory?directoryMustExist=true

In Assimbly you select the scheme "file" then set the context "/pathToDirectory". Below the context you choose options if needed.

![FromEndpoint](https://github.com/assimbly/documentation/blob/master/File_From_Endpoint.JPG)

Mostly the context is fixed, but you can also set it dynamically with a header ${header.MyHeader}.

### Components
    
When you need more information about the components and its options you can click on the Camel button. This links to the latest [Camel Component Reference](https://camel.apache.org/components/latest/). The Assimbly buttons links to the [components](https://github.com/assimbly/gateway/wiki/components) information on this wiki. The Assimbly wiki enhances the Camel documentation with explanation, examples and screenshots.


## Running a flow

A flow have 5 basic actions:

* Start
* Stop
* Pause
* Resume
* Restart

From the main page the actions which are available have active buttons. When you start a flow you can see the status of flow change from inactive to active. In case of an error the status button gets red. You can hover the status button to get more info. 

## Headers

Message headers are properties messages. Each property consist of key/value. Values can be set as a constant or with 
a scripting language (jsonpath, xpath, groovy and simple). 

[More info on Headers](https://github.com/assimbly/gateway/wiki/Headers)


## Services

Services can be used by endpoints for example to set up connection to a remote database or broker. For these endoints the service is required, otherwise the service field is diabled

[More info on Services](https://github.com/assimbly/gateway/wiki/Services)