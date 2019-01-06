The JDBC service creates a (shared) connection to a JDBC database.

## Required fields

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
