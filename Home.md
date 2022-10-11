Welcome to the jasync-sql wiki!  

jasync-sql is simple, async, Netty-based, performant and reliable database driver written in Kotlin. 
This is not supposed to be a JDBC replacement, these drivers aim to cover the common process of _send a statement, get a response_ that you usually see in applications out there.

Supported databases:
* [MySQL](https://www.mysql.com/)
* [MariaDB](https://mariadb.org/) - Not tested but should be compatible with MySQL.
* [MemSQL](https://www.memsql.com/) - via the MySQL Driver.
* [PostgreSQL](https://www.postgresql.org/)
* [CockroachDB](https://github.com/cockroachdb/cockroach) - Using PostgreSQL driver (Not tested).

Content:

* [Overview](Home) (This page)
* [Getting started](Getting-Started)
* [Configuring and Managing Connections](Configuring-and-Managing-Connections)
* [Executing Statements](Executing-Statements)
* [Examples](https://github.com/jasync-sql/jasync-sql/tree/master/samples)
* [API Overview](API-Overview)
* [Type Safety](Type-Safety)
* [Kotlin Specific API](Kotlin-API)
* [Native Transport & Unix Domain Socket](Native-Transport-&-Unix-Domain-Socket)
* [Interceptors](Interceptors)
* [Migrating from Mauricio Driver](Mauricio-Driver-Migration)
* [Using the Object Pool](Object-Pool)
* [FAQ](FAQ)
* [Known Issues](Known-Issues)
* [Links](Links)
* Internals
  * [Connection Pool](Connection-Pool)
  * [Netty](Netty)
  * [Query Timeout](Query-Timeout)
  * Supported Data Types
    * [MySQL Types](MySQL-Types)
    * [PostgreSQL Types](PostgreSQL-Types)
  * [MySQL Supported Protocol Encoding](MySQL-Supported-Encoding)


Usually, querying a database include 3 layers: Driver API, Connection Pool, and ORM or another way to get type safety. This library has all those:
* A driver.
* A connection pool. 
* a-la-JDBC [type safety](Type-Safety).

It is possible to use the driver separately and to write your own lib to provide other parts. [scalike-jdbc-async](https://github.com/scalikejdbc/scalikejdbc-async) did something similar to the original lib.

