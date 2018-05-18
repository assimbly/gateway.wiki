The SQL component lets you query a database.

## URI

query

## URI Examples

for a queue named 'order' just add

`select orderid,amount from order`

or 

`insert into order(orderid,amout) values (1,1000)`

## Common options

For all options, see
[Camel documentation](https://github.com/apache/camel/blob/master/components/camel-sql/src/main/docs/sql-component.adoc)