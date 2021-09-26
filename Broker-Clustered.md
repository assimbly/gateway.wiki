# How to set up a clustered broker for ActiveMQ Artemis?

This chapter explains the steps to set up a clustered broker with the following goals:

* Symmetric cluster: Every node in the cluster is connected to every other node in the cluster.
* High availability: Continuiaton of the environment after failure (without message loss).
* Encryption: Communication between broker nodes and client is encrypted (with SSL/TLS).
* Dynamic discovery: Broker nodes and clients can automatically detect each other.
* Load balancing: Message load get spreaded over the cluster.

Within ActiveMQ Artemis there are often multiple ways to achieve those goals. They are extensively described in the official documentation:

* [Clusters](https://activemq.apache.org/components/artemis/documentation/latest/clusters.html)
* [High availability and Failover](https://activemq.apache.org/components/artemis/documentation/latest/ha.html)
* [SSL/TLS](https://activemq.apache.org/components/artemis/migration-documentation/ssl.html)

For the various possible configurations, there are a lot of [examples](https://activemq.apache.org/components/artemis/documentation/latest/examples.html 
). In this guide we focus an typical set up for a cluster with Assimbly.


## Encryption (TLS/SSL)

### Certificates

### Cluster password


## Cluster

### Basic setup

### Dynamic discovery

### Load balancing

### High Availability


## Clients





