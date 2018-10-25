### Q: I inserted a row, how do I get an auto-incremented id?

A: In MySQL `MySQLQueryResult` has a field `lastInsertId`. There are other solutions as well as described here: http://www.mysqltutorial.org/mysql-last_insert_id.aspx.  
In PosgreSQL use [Insert with Returning](https://stackoverflow.com/questions/2944297/postgresql-function-for-last-inserted-id).

### Q: Are transactions supported?

A: Yes, see `Connection.inTransaction()`.

### Q: Is SSL supported?

A: It is supported for PostgreSQL. Use `SSLConfiguration` to configure SSL.

### Q: Are spatial types supported?

A: No, but it is possible to work around that on a query use `astext()`. See more details here: https://github.com/jasync-sql/jasync-sql/issues/30.

To see the full list of supported types got to the relevant readme:
* [MySQL](https://github.com/jasync-sql/jasync-sql/blob/master/mysql-async/README.md)
* [PostgreSQL](https://github.com/jasync-sql/jasync-sql/blob/master/postgresql-async/README.md)
