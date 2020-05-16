Welcome to the Assimbly Gateway wiki!

At this wiki you can find information on [using](https://github.com/assimbly/gateway/wiki/user-guide) and [developing](https://github.com/assimbly/gateway/wiki/development) Assimbly gateway. 

# What is Assimbly?

Assimbly is an open source initiative to create modular integration components which users can 'Assemble' together. 

# What is Assimbly Gateway?

The gateway lets you send data messages between endpoints (a flow). The purpose of Assimbly is to connect these endpoints with the help of a webgui. 

Mostly one of these points is always the same (for example a broker or REST API) and the other endpoint varies.

![Assimbly Connector](https://github.com/assimbly/documentation/blob/master/assimbly_connector.jpg)

On the background Apache Camel does the actual work. Assimbly only implements the point-to-point(s) intergration pattern of Camel. So if data only needs to transfered it can connect any supported endpoint by the [Assimbly Connector](https://github.com/assimbly/connector) directly.

![Assimbly](https://github.com/assimbly/documentation/blob/master/Assimbly.png)

# Why Assimbly Gateway?

There are a lot of protocols and technologies in the world. These not always fit well together. Apache Camel is a great integration framework to let two parties exchange data. Camel provides several ways to create integration solutions, but is very extensive. The gateway provides a web application where you can easily configure flows (or routes as Camel calls them) and keep oversight. More on the rationale and advantages of Assimbly can be found at the [background page](https://github.com/assimbly/gateway/wiki/Rationale-&-Advantages) page.

# Where can I find Assimbly Gateway?

Get the latest [release](https://github.com/assimbly/gateway/releases)

Follow the [Quick Start](https://github.com/assimbly/gateway/wiki/quick-start) to get started.

All code and resources are on Github. So to develop you have to clone the Git repositories and build the gateway from source (see also [development](https://github.com/assimbly/gateway/wiki/development)). 

# Who is behind Assimbly Gateway?

Assimbly was created by [Raymond Meester](https://www.linkedin.com/in/raymond-meester-475b79147/?lipi=urn%3Ali%3Apage%3Ad_flagship3_feed%3BZgnirpSkS0iocJqfwFQIiA%3D%3D). The idea came from that in practice that there are a lot integration modules that simply don't work. On the other hand there are great integration frameworks that needs too much (Java) knowledge. The project was initially sponsored by [Caesar](https://caesarexperts.nl/) in cooperation with [ElanWave](http://elanwave.com/). Now it's open source, so for anyone to use or to contribute. See also [contributors](https://github.com/assimbly/gateway/graphs/contributors)  and [contributions](https://github.com/assimbly/gateway/blob/master/CONTRIBUTING.md).



