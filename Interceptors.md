Interceptors allow operating on queries globally from a single point. This can simplify cross-cutting concerns like logging, tracing, metrics measurements, and thread local transformations.

## Implementation

To implement an interceptor, one should inherit from `QueryInterceptor`. There are methods that allow intercepting a query or a prepared statement.

For example, the below method gets the query string and is expected to return it.
```kotlin
fun interceptQuery(query: String): String
```

Manipulating the value and returning a different value allows manipulating statements globally.

The `interceptQueryComplete` allows installing a hook on the result itself in a similar manner.

Once interceptor is implement it, add it to the pool configuration or connection configuration.

## MDC Support

This allows passing the MDC context along the request and back on the response. To add it, install the built-in `MdcQueryInterceptorSupplier`.