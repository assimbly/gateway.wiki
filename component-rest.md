The REST component can be used for host or calling REST Webservices

## URI

method:path[:uriTemplate]

Mostly the method is "get" or "post" and path some URL

## URI Examples

`get:test`

`get:test:{id}`

## Common options

* consumes 
* produces

Specifies the media type such as: text/xml or application/json

For all options, see
[Camel documentation](https://github.com/apache/camel/blob/master/camel-core/src/main/docs/rest-component.adoc)
