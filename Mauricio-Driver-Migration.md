jasync-sql is compatible with the project it was forked from: https://github.com/mauricio/postgresql-async.  
It has the following known changes:
* Packages names were changed from `com.github.mauricio.async.*` to `com.github.jasync.sql.*`.
* There is a Kotlin dependency instead of Scala dependency.
  * BigDecimal usage in the API was changed from `scala.math.BigDecimal` to `java.math.BigDecimal`.
  * Duration type was changed.
  * Scala Seq was changed to Java List etc'.