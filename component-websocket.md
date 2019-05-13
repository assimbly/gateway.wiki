WebSocket is a computer communications protocol, providing full-duplex communication channels over a single TCP connection. The WebSocket protocol was standardized by the IETF as RFC 6455 in 2011, and the WebSocket API in Web IDL is being standardized by the W3C. 

## URI

http(s)://hostname

The hostname. The default value is 0.0.0.0. Setting this option on the component will use the component configured value as default.

## URI Examples

http(s)://example
    
## Common options

port:
The port number. The default value is 9292. Setting this option on the component will use the component configured value as default.

resourceUri:
Name of the websocket channel to use

options;
The Jetty Websocket component supports 14 options

For all options, see
[Camel documentation](https://github.com/apache/camel/tree/master/components/camel-websocket/src/main/docs/websocket-component.adoc)