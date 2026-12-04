Welcome to the Assimbly wiki!

At this wiki, you can find information on [using](https://github.com/assimbly/gateway/wiki/user-guide) and [developing](https://github.com/assimbly/gateway/wiki/development) Assimbly. 

# What is Assimbly?

Assimbly is an open source initiative to create modular integration modules which users can 'Assemble' together. Examples of modules are:

* Flows
* Camel Routes
* Scripts
* Brokers
* APIs

Assimbly builds on top of integration frameworks like Apache Camel and Apache ActiveMQ and adds APIs and web UI on top of them:

![Assimbly](https://github.com/assimbly/documentation/blob/master/Assimbly.png)


# Why Assimbly Gateway?

There are a lot of technologies out there that do not always work well together. Apache Camel is a great integration framework that allows two parties to exchange data. Camel provides several ways to create integration solutions, but it is very comprehensive. The gateway provides a web application where you can easily configure flows or routes (as Camel calls them) and keep track of them. More about the reasons and advantages of Assimbly can be found on the  [background page](https://github.com/assimbly/gateway/wiki/Rationale-&-Advantages) page.

## Assimbly vs. other Camel runtimes

Other Camel runtimes are code-first frameworks for Java developers. Assimbly Gateway is a browser-managed integration server for running and changing multiple Flows at runtime.

| If you want… | Choose |
| :--- | :--- |
| One server to build, test, start and stop many Flows, APIs and queues in a browser | **Assimbly Gateway** |
| Minimal standalone routes or quick CLI scripts | **Camel Main / JBang** |
| Code-first Java microservices with Spring and CI/CD | **Camel on Spring Boot** |
| Low-memory, fast-startup Kubernetes or native containers | **Camel on Quarkus** |

Coming from **Apache Karaf** (dropped in Camel 4)? Assimbly brings back the shared multi-flow runtime model — without OSGi.

# Where can I find Assimbly Gateway?

To get started: follow the [Quick Start](https://github.com/assimbly/gateway/wiki/quick-start).

Get the latest [release](https://github.com/assimbly/gateway/releases).

# Who is behind Assimbly Gateway?

Assimbly was created by [Raymond Meester](https://www.linkedin.com/in/raymond-meester-475b79147/?lipi=urn%3Ali%3Apage%3Ad_flagship3_feed%3BZgnirpSkS0iocJqfwFQIiA%3D%3D). The idea came from that in practice that there are a lot of integration modules that simply don't work. On the other hand, there are great integration frameworks that need too much programming knowledge. The project was initially sponsored by [Caesar](https://caesar.nl/). Now it's open source, so for anyone to use or to contribute. See also [contributors](https://github.com/assimbly/gateway/graphs/contributors) and [contributions](https://github.com/assimbly/gateway/blob/master/CONTRIBUTING.md).



