Welcome to the jasync-sql wiki!  

jasync-sql is simple, async, Netty-based, performant and reliable database driver written in Kotlin. 
This is not supposed to be a JDBC replacement, these drivers aim to cover the common process of _send a statement, get a response_ that you usually see in applications out there.

Supported databases:
* MySQL
* PostgreSQL

Content:

* [Overview](Home) (This page).
* [Getting started](Getting-Started)
* [API Overview](API-Overview)
* [Kotlin Specific API](Kotlin-API)
* [FAQ](FAQ)
* Internals
  * [Connection Pool](Connection-Pool)
  * [Netty](Netty)
  * [Query Timeout](Query-Timeout) 


Usually, querying a database include 3 layers: Driver API, Connection Pool, and ORM or another way to get type safety. At the moment, this library implements both a driver and a connection pool. It is possible to use the driver separately.

