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
