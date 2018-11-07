# Overview
This page describes executing statements and getting the result with the driver.

The examples in this page are in Kotlin and use coroutines with `SuspendingConnection`. To obtain a `SuspendingConnection` call `connection.asSuspending` property.
The examples are similar to Java. In Java you will work with `Connection` directly and all results are using callbacks with `CompletableFuture`. Other than that the lib interface is the same.

## Query

Let's see how to execute a query on a table with the following create definition:
```sql
CREATE TABLE users (
  id INT NOT NULL AUTO_INCREMENT ,
  name VARCHAR(255) CHARACTER SET 'utf8' NOT NULL,
  PRIMARY KEY (id) 
);
```

A simple insert statement will look like that:
```kotlin
val queryResult: QueryResult = connection.sendQuery("INSERT INTO users (name) VALUES ('Boogie Man')")
queryResult.rowsAffected // 1 row affected
// for MySQL
(queryResult as MySQLQueryResult).lastInsertId // 1 (last inserted id)
```
A simple select statement will look like that:
```kotlin
val queryResult: QueryResult = connection.sendQuery("SELECT * FROM users")
val result: ResultSet = queryResult.rows!! // in case we know there are returned rows
result[0]["id"] // 1
result[0][0] // 1
result[0]["name"] // 'Boogie Man'
// also possible to get type safe result
result[0].getInt("id") // 1 
```
