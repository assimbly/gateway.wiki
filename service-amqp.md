The AMQP service creates a (shared) connection to an AMQP broker. For this it uses a [QPID client](https://qpid.apache.org/)

## Required fields

* url

Note: On an authorized client you need username and password. If not needed you can delete them from the service properties

Example

* url (amqp): amqp://localhost:5672
* multiple urls: failover:(amqp://localhost:5673,amqp://localhost:5674)
* urls with options: failover:(amqp://localhost:5673,amqp://localhost:5674)?maxInactivityDurationInitialDelay=60000

### Screenshot

![AMQP](https://github.com/assimbly/documentation/blob/master/services/amqp/AMQP_Connection.JPG)

