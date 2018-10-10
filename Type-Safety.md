In jasync-sql, type safety for values is implemented similar to `JDBC`. Means it is the user responsibility to pick the correct type that was returned from the database.

`RowData` contains methods such as `getInt()`, `getString()` etc'

For Generic usage, use `getAs()` method that allows casting to any given type.