## Common API:
```
Connection
----------------
Configuration - How to connect to the database (ie connection url).
SSLConfiguration - Holds the configuration that is SSL related.
Connection - The interface to execute queries and statements on the database.
ConnectionPool - An implementation of pooling over connections.
PoolConfiguration - Configuration for the connection pool (How many connections etc')
PartitionedConnectionPool - A connection pool implementation with partitions to reduce blocking ops on the pool.


Sql query result
----------------
QueryResult - Hold the entire result include status message.
ResultSet - Hold the rows that returned.
RowData - data of one row from the result.
```

