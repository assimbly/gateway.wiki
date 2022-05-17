The AMQP connection creates a (shared) connection to an AMQP broker. For this it uses a [QPID client](https://qpid.apache.org/)

## Required fields

* URL

The basic URL is _amqp://host:port_

_Examples:_

* amqp url: amqp://localhost:5672
* amqps url: amqps://localhost:5672
* multiple urls: failover:(amqp://localhost:5673,amqp://localhost:5674)
* urls with options: failover:(amqp://localhost:5673,amqp://localhost:5674)?maxInactivityDurationInitialDelay=60000

Notes: 

* Amqps urls are automatically connected to the [certificate store](https://github.com/assimbly/gateway/wiki/TLS-Certificates).
* On an authorized client you need username and password. If not needed you can delete them from the service properties.

### Screenshot

![AMQP](https://github.com/assimbly/documentation/blob/master/services/amqp/AMQP_Connection.JPG)

