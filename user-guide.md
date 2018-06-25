# User guide

work in progress...

## installation

## first start

On first login you can not create flows yet. First a gateway needs to be created. Currently there are two types of gateways:

1. Adapter
2. Broker

In the first option Assimbly acts as an intermediary (adapter) between two points. Assimbly is thus a gateway to an external resource like a database or a broker. If for example it's an adapter for a SFTP server you select SFTP as default endpoint types.

In the second option an embedded ActiveMQ broker is started when the gateways starts. 


## What is a flow?

A flow is data moving between endpoints. The flows starts at the "from endpoint" and ends at the "to endpoint". There can be multiple to endpoints as destination. If something goes wrong the message is send to an error endpoint. The error is obligatory, so the message can always be delivered.

A flow is in the background executed as a Camel route, so why is it call a flow. There are two reasons for this

1. A Camel route supports al kind of integration patterns. So a flow is always a route, but not the other way around. It's a simplification of a route. For Assimbly we decide explicitely not to support them, you need some kind of ESB or dataflow system for that functionality. We may support a simple filter or transform mechanism if really needed.
2. A Java API (interface) is build on top of the Camel implemenation. So if needed one can implement another Integration framework like Spring Integration or create an own implementation.    

## creating a flow




## running a flow

## services

## headers

## environment variables

## maintainance