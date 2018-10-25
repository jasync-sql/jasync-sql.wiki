Although `jasync-sql` is mostly written in Kotlin, most of the API's are written so it will be easily used from Java as well as Kotlin.  
This page describes API's that are intended to use from Kotlin code.

* ResultSet - operator `invoke`.
* RowData - operator `get` and `invoke`, generic casting.
* `Configuration` and `PoolConfiguration` are data classes, so `copy` can be easily used.  

Kotlin coroutines are not supported out of the box yet but can be used via extensions. [Here is an example](https://medium.com/@OhadShai/async-with-style-kotlin-web-backend-with-ktor-coroutines-and-jasync-mysql-b34e8c83e4bd).

Once `kotlinx.coroutines` will get to GA, we will add support for it. 

An example Kotlin project can be found here: https://github.com/jasync-sql/jasync-sql/tree/master/samples/ktor