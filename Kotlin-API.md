Although `jasync-sql` is mostly written in Kotlin, most of the API's are written so it will be easily used from Java.  
This page describes API's that are intended to use from Kotlin code.

* ResultSet - operator `invoke`.
* RowData - operator `get` and `invoke`, generic casting.
* `Configuration` and `PoolConfiguration` are data classes, so `copy` can be easily used.  