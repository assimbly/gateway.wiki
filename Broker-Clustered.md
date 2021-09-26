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


## Basic setup

This setup assumes there are two broker nodes on two servers. Thus

* An Assimbly instance is installed on server1
* An Assimbly instance is installed on server2

1. Now go the broker page (Broker --> Manage) 
2. Create a default ActiveMQ Artemis
3. Give the broker the name "01" and save the broker (all setting can be default).

Now the broker is a local single node broker. It already can be started and stopped.

## Encryption (TLS/SSL)

### Certificates

For server1:

1. Go to settings --> certificates
2. Create a self-signed certificates and store it in the keystore (give the certificate the DNS name of the server, i.e. server1).
3. Export the (public) certificate.

For server2:

1. Go to settings --> certificates
2. Create a self-signed certificates and store it in the keystore (give the certificate the DNS name of the server, i.e. server2).
3. Export the (public) certificate.

Now import the exported certificate of server1 in the the certificate store of server 2 (upload --> certificate --> truststore). Also import the exported certifcate of server2 and upload this the certificate store of server1 (upload --> certificate --> truststore).

### Cluster password

The broker configuration can normally be changed from within Assimbly or on the server. Both are password protected. It's however also possible to make the password of the broker also encrypted.

1. Go to setting --> environment variables
2. Create a encrypted variable

## Cluster

### Edit broker configuration

1. Go to broker --> manage --> edit

2. First thing we do is change the default cluster password

      <cluster-user>admin</cluster-user>
      <cluster-password>admin</cluster-password>

 with the encrypted cluster password:

      <cluster-user>admin</cluster-user>
      <cluster-password>ENC(GAWgr6Mmf8m4xDV43zhm17Qa19lO6lNbhHJWOmOscPFqY7uZsnRV8ikj7S0vMG15)</cluster-password>
	  <password-codec>org.assimbly.broker.decoder.AssimblyCodec</password-codec>

if the broker is installed on Linux and [ASYNC library](https://activemq.apache.org/components/artemis/documentation/latest/persistence.html) (libaio) is installed it is recommend to change the journaltype form

      <journal-type>NIO</journal-type>

to 

      <journal-type>ASYNCIO</journal-type>

Last is enable SSL on the acceptors:

```xml
      <acceptors>
        <acceptor name="artemis">tcp://0.0.0.0:61616?sslEnabled=true;keyStorePath=/data/assimbly/broker/.assimbly/security/keystore.jks;keyStorePassword=supersecret;tcpSendBufferSize=1048576;tcpReceiveBufferSize=1048576;protocols=CORE,STOMP,AMQP,HORNETQ,OPENWIRE</acceptor>
        <acceptor name="amqp">tcp://0.0.0.0:5672?enabledProtocols=TLSv1.2;sslEnabled=true;keyStorePath=/data/assimbly/broker/.assimbly/security/keystore.jks;keyStorePassword=supersecret;tcpSendBufferSize=1048576;tcpReceiveBufferSize=1048576;protocols=CORE,AMQP;useEpoll=true;amqpCredits=1000;amqpLowCredits=300</acceptor>        
      </acceptors>
```

### Dynamic discovery

Now we can setup dynamic discovery:

1. Add connector

```xml
       <connectors>
           <connector name="netty-connector">tcp://server1:61616?sslEnabled=true;trustStorePath=/data/assimbly/broker/.assimbly/security/truststore.jks;trustStorePassword=supersecret</connector>
        </connectors>
```

Note the acceptor should point at your truststore. The place where assimbly stores can be set either by command line parameters (otherwise it's store in the user home directory). This directory is printed on startup

2. Add broadcast group

```xml
    <broadcast-groups>
       <broadcast-group name="test-broadcast-group">
        <group-address>${udp-address:231.7.7.7}</group-address>
        <group-port>9876</group-port>
        <broadcast-period>2000</broadcast-period>
        <connector-ref>netty-connector</connector-ref>
       </broadcast-group>
    </broadcast-groups>
```

3. Add discovery group

```xml
      <discovery-groups>
         <discovery-group name="test-discovery-group">
            <group-address>${udp-address:231.7.7.7}</group-address>
            <group-port>9876</group-port>
            <refresh-timeout>10000</refresh-timeout>
         </discovery-group>
      </discovery-groups>
```

**Note:** to use dynamic discovery there must an open UDP port by the firewall on each server. In this case it's port 9876. If the port is configured correctly you can use the netstat command. If that's not the case then you need to configure the firewall. If this is not possible than you can use either jgroups or static connectors (see cluster documentation of Artemis).

4. Add cluster connection:

```xml
    <cluster-connections>
       <cluster-connection name="test-cluster">
          <connector-ref>netty-connector</connector-ref>
          <retry-interval>500</retry-interval>
          <use-duplicate-detection>false</use-duplicate-detection>
          <message-load-balancing>STRICT</message-load-balancing>
          <max-hops>1</max-hops>
          <discovery-group-ref discovery-group-name="test-discovery-group"/>
       </cluster-connection>
    </cluster-connections>
```


### Load balancing

In the example "message-load-balancing" is set to "STRICT". This means every node get exactly the same amount of messages. For example sending 10 messages to the cluster with two nodes then each nodes gets 5 messages. The other option is to set the parameter to "ON-DEMAND". This is the default parameter where the broker determines itself where to load goes.

### High Availability

There are multiple options for high availibility. In this case we want every node to be active where every node is colocated (both live and backup)

```xml
    <ha-policy>
       <replication>
          <colocated>
             <backup-request-retries>44</backup-request-retries>
             <backup-request-retry-interval>33</backup-request-retry-interval>
             <max-backups>3</max-backups>
             <request-backup>false</request-backup>
             <backup-port-offset>33</backup-port-offset>
             <master>
                <group-name>01</group-name>
                <check-for-live-server>true</check-for-live-server>
                <cluster-name>test-cluster</cluster-name>
             </master>
             <slave>
                <group-name>02</group-name>
                <max-saved-replicated-journals-size>22</max-saved-replicated-journals-size>
                <cluster-name>test-cluster</cluster-name>
                <restart-backup>false</restart-backup>
                <scale-down>
                   <discovery-group-ref discovery-group-name="test-discovery-group"/>
                </scale-down>
             </slave>
          </colocated>
       </replication>
    </ha-policy>
```


## Clients


## Complete example of the broker.xml


