### Q: I inserted a row, how do I get an auto-incremented id?

A: In MySQL `MySQLQueryResult` has a field `lastInsertId`. In PosgreSQL use [`Insert` with `Returning`](https://stackoverflow.com/questions/2944297/postgresql-function-for-last-inserted-id).

### Q: Is transaction supprted?

A: Yes, see `Connection.inTransaction()`.

### Q: Is SSL supported?

A: It is supported for PostgreSQL. Use `SSLConfiguration` to configure SSL.