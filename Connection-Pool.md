A connection pool is used for two reasons:
* Reusing connections - Since the overhead of initiating a connection to the database is high (handshake etc'), connection pools allow keeping connections alive thus reducing that overhead.
* Limiting resources - Creating a DB connection per user request can be overwhelming to the DB. The pool used as a barrier, limiting the number of max connections.

There are many implementations of connection pool for JDBC. However, we can not use those in an async driver since we except not to block a thread when a connection is not available, but get a `Future` that will be completed when the connection is ready.

`ConnectionPool` is implementing the `Connection` interface for covenience, allows using it just as one would use a regular connection. Behind the scene `ConnectionPool` uses `ObjectPool` to keep connections. 
There are 3 types of pools:
* `SingleThreaded` - it occupies a dedicated thread for connection management in order to avoid concurrency issues. See more explanation how that works [here](https://github.com/Kotlin/kotlinx.coroutines/blob/master/docs/shared-mutable-state-and-concurrency.md#thread-confinement-fine-grained). This method is problematic because operations are done one after another. On top of that, there are couple of operations that are blocking: creating a connection and testing idle connections. There are various issues for high latency when working in some scenarios.
* `PartitionedPool` - a workaround to the blocking issue with `SingleThreadedConnectionPool` that create multiple `SingleThreaded ConnectionPools` each with its own worker. The pool is selected by a modulus on `thread id`.
* `ActorBasedConnectionPool` - a new implementation of object pool based on an Actor. More info about it here: https://medium.freecodecamp.org/how-to-implement-an-object-pool-with-an-actor-in-kotlin-ed06d3ba6257

Main classes in the API:
* `AsyncObjectPool` interface.
* `ConnectionPool` implementation which works with `SingleThreadedAsyncObjectPool`.
* `PartitionedConnectionPool` implementation.
* `PoolConfiguration` - hold the configuration.
* `ObjectFactory` - interface responsible to create/validate/destroy actual connections. There are 2 implementations: `MySQLConnectionFactory` and `PostgreSQLConnectionFactory`.

