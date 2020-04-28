The **SQL component** lets you query a database.

## URI

**query**

Note: The query is just a normal SQL query like a select, insert or call. However you don't need the `;` to close the statement. Recommended is to first test the query with a SQL Client like [DBeaver](https://dbeaver.io/) and then copy the SQL to Assimbly.

## URI Examples

### Select Example 

For a table named 'order' just add the following SQL

`SELECT orderid,amount FROM order`

### Insert Example

Insert the value orderid=1 and amount=1000

`INSERT INTO order(orderid,amount) VALUES (1,1000)`

### Call Example

For calling a stored procedure with parameter=20

CALL PROCEDURENAME(20)

### Headers

It's also possible to user header values in SQL queries. [Check here to get more info on headers](https://github.com/assimbly/gateway/wiki/Headers).

The insert example would then be

`insert into order(orderid,amount) values (:#orderid,:#amount)`

You can also put the whole body into a header. Then calling the stored procedure will be: 

`CALL PROCEDURENAME(:#body)`

## Service

In order to make a connection to the database you first need to create a service of type "[JDBC connection](https://github.com/assimbly/gateway/wiki/service-jdbc)". This service is required.".

## Screenshots

![SQL_STOREDPROCEDURE](https://github.com/assimbly/documentation/blob/master/components/sql/SQL_STOREDPROCEDURE.JPG)

## Common options

The option delay `delay` is often set on the FROM endpoint. This sets the polling interval the query is executed.

For all options, see [Camel documentation](https://github.com/apache/camel/blob/master/components/camel-sql/src/main/docs/sql-component.adoc)