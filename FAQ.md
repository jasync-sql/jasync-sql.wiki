### Q: I inserted a row, how do I get an auto-incremented id?

A: In MySQL `MySQLQueryResult` has a field `lastInsertId`. There are other solutions as well as described here: http://www.mysqltutorial.org/mysql-last_insert_id.aspx.  
In PosgreSQL use [Insert with Returning](https://stackoverflow.com/questions/2944297/postgresql-function-for-last-inserted-id).

### Q: Are transactions supported?

A: Yes, see `Connection.inTransaction()`.

### Q: Is SSL supported?

A: It is supported for PostgreSQL. Use `SSLConfiguration` to configure SSL.

### Q: Are spatial types supported?

A: No, but it is possible to work around that on a query use `astext()`. See more details here: https://github.com/jasync-sql/jasync-sql/issues/30.

The full list of supported types available here:
* [MySQL](https://github.com/jasync-sql/jasync-sql/blob/master/mysql-async/README.md)
* [PostgreSQL](https://github.com/jasync-sql/jasync-sql/blob/master/postgresql-async/README.md)

### Q: I am getting the following error: `prepared statement "X" does not exist`. What can cause this?

A: Prepared Statements are compiled once and stored per connection both on the DB and on a cache in the client. This error means that the statement is missing in the DB (by ID). It can be caused by various reasons. For example, a proxy such as [pgbouncer](https://pgbouncer.github.io/) in `transaction` mode is dropping the connection in the proxy without notifying the client. To overcome that either set `sendPreparedStatement(..., release=true)` or change how the proxy is configured.

### Q: How can I see the message begin sent and received between the driver and the server?

A: turn on trace logging for `com.github.jasync.sql.db`. To debug pool related issue define 'com.github.jasync.sql.db.pool' instead.

### Q: How can I obtain the specific error code received from the db?

A: Cast the exception to [MySQLException](https://github.com/jasync-sql/jasync-sql/blob/master/mysql-async/src/main/java/com/github/jasync/sql/db/mysql/exceptions/MySQLException.kt) or postgres [GenericDatabaseException](https://github.com/jasync-sql/jasync-sql/blob/master/postgresql-async/src/main/java/com/github/jasync/sql/db/postgresql/exceptions/GenericDatabaseException.kt) similar to how it was done [here](https://github.com/jasync-sql/jasync-sql/blob/e9896d615b3b997ca0f05a67f21f6ab40f54bbaf/r2dbc-mysql/src/main/java/JasyncStatement.kt#L110).  
There are also other types of exceptions that can be thrown.  
The full list is: [common](https://github.com/jasync-sql/jasync-sql/tree/master/db-async-common/src/main/java/com/github/jasync/sql/db/exceptions), [mysql](https://github.com/jasync-sql/jasync-sql/tree/master/mysql-async/src/main/java/com/github/jasync/sql/db/mysql/exceptions), [postgres](https://github.com/jasync-sql/jasync-sql/tree/master/postgresql-async/src/main/java/com/github/jasync/sql/db/postgresql/exceptions).

### Q: Is R2DBC version < 1 supported?

A: The removal of `getColumnNames` method was backward incompatible with r2dbc-spi 0.9.1.  
Therefore, jaync-sql 2.0.8 will be the last version that's compatible with r2dbc <= 0.9.1.