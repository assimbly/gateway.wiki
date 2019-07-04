# What is a broker gateway?

A broker means that distributed systems can send or receive messages to queues or topics. A queue is sequence of messages. Those messages can be received by only one consumer. In a topic every consumer (subscriber) receives a copy of the message. The broker manages those queues and topics. 

![Queue](https://github.com/assimbly/documentation/blob/master/Queue.png)

A broker gateway means that the broker acts as gateway for a specific application. Several applications can send or receive messages to the broker while the application (or other software) does the opposite.

Assimbly can run brokers embedded. This means applications can send or receive messages directly to the broker on Assimbly or use an Assimbly flows to get or put messages on the broker.

# Why a broker gateway?

A broker has several advantages. 

1. Transport layer. An application only needs to implement this protocol and don't care about others. There is a single layer of transport. Applications don't need to be connected directly, but use the broker as intermediary layer.
2. Delivery guarantees: Messages are transported in a reliable way. With for example file systems or FTP a message can be deleted from the file system or locked by the file system.
3. Scaling: Brokers normally scale well even though data volumes changes.
4. Buffering: In case of high volumes it buffers messages, so that consumers don't need to scaled for peak volumes.
5. Security: Control the way systems/users can send or receive messages.

See also: [message-queues-12-reasons](https://stackify.com/message-queues-12-reasons/)

# ActiveMQ Classic or ActiveMQ Artemis

Assimbly supports two brokers: [ActiveMQ](http://activemq.apache.org/) Classic and ActiveMQ Artemis. Both are supported well by Camel. Use ActiveMQ if you need a stable and well documented broker. Use Artemis if performance and cloud are more important. Artemis is expected to become the new version of ActiveMQ.
