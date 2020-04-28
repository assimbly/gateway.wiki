The JDBC service creates a (shared) connection to a JDBC database.

More info on creating and managing [services](https://github.com/assimbly/gateway/wiki/Services)

## JDBC Service: Required fields

* url (JDBC url to the broker)
* driver (driver to choose, currently MySQL and PostgreSQL are supported)
* username
* password

## Examples

MySQL:

* url: jdbc:mysql://localhost/dbname
* driver: com.mysql.jdbc.Driver
* username: example
* password: secret

PostgresSQL:

* url: jdbc:postgresql://localhost/dbname
* driver: org.postgresql.Driver
* username: example
* password: secret

SQLServer (MS SQL):

* url: jdbc:microsoft:sqlserver://localhost/dbname
* driver: com.microsoft.sqlserver.jdbc.SQLServerDriver
* username: example
* password: secret

Oracle:

* url: jdbc:oracle:thin:@serverhost:1521/mydatabase
* driver: oracle.jdbc.driver.OracleDriver
* username: example
* password: secret

## Examples

Oracle connection:

![OracleConnection.JPG](https://github.com/assimbly/documentation/blob/master/services/jdbc/OracleConnection.JPG)

