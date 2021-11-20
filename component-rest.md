The REST component can be used for host or calling REST Webservices

## URI

method:path[:uriTemplate]

Mostly the method is "get" or "post" and path some URL

## URI Examples

`post:test`

`post:test:{id}`

## Common options

* host (the name and port of the server to host or send to)
* consumer component name (value are: jetty, undertow, servlet)
* consumes (Specifies the media type such as: text/xml or application/json)
* produces (Specifies the media type such as: text/xml or application/json)

## Example

![From_Endpoint_REST](https://github.com/assimbly/documentation/blob/master/components/rest/REST_Endpoint.PNG)

For all options, see
[Camel documentation](https://github.com/apache/camel/blob/master/camel-core/src/main/docs/rest-component.adoc)
