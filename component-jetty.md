The **Jetty component** consumes messages from a Jetty server. Use this component to host an HTTP endpoint and listen for messages. If you only need an HTTP client, then use the [HTTP component](https://github.com/assimbly/gateway/wiki/component-http4).

## Path

http://hostname[:port][/resourceUri]

## Path Examples

http://0.0.0.0:8080/myendpoint/

or

http://myserver/myendpoint

## HTTPS

It's possible to set the Jetty component with HTTPS (SSL). For example:

https://0.0.0.0:8080/myendpoint/

Set the option "SSL Context Parameter" with the value "#ssl"

Note that .p12 certificates need to be added to the Assimbly keystore manually. The keystore is located in {user.home}/.assimbly/security
Other certificates can be added from the GUI. See [TLS Certificates](https://github.com/assimbly/gateway/wiki/TLS-Certificates)

## Common options

For all options, see [Camel documentation](https://camel.apache.org/components/3.17.x/jetty-component.html).
