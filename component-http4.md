The http(s)4 component calls a http(s) urls. It can be used on the client site to get or post HTTP messages.

## URI

If you have to call a http url then you can use the HTTP4 component. When calling a https url use the HTTPS4 component. For the URI you only need the part after 'http(s)://'.

For example for the URL: https://example.com/order you need only need to add _example.com/order_ to Assimbly. 

## URI Examples

`http4://localhost:8080/order`

or

`https4://example.com/order`

## HTTPS

For HTTPS (SSL/TLS certificates) you can use the HTTPS4 component. Assimbly has TLS support build-in.

[How to work with TLS Certificates?](https://github.com/assimbly/gateway/wiki/TLS-Certificates)

## Response messages

When you are doing posting a message you can set a (constant) message header "ReplyTo". For example ReplyTo=articleResponse. In that case the response message will be posted to the endpoint "VM://articleResponse". With another Assimbly flow you can set the From endpoint to "VM://articleResponse" and send the response to any endpoint you like.

## Common options

For all options, see
[Camel documentation](https://github.com/apache/camel/blob/master/components/camel-http4/src/main/docs/http4-component.adoc)

## Hosting an endpoint

If you need an instance hosting a HTTP endpoint and listen to incomming message then you need the [Jetty component](https://github.com/assimbly/gateway/wiki/component-jetty)