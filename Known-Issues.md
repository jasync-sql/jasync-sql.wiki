### PgBouncer
[PgBouncer](https://pgbouncer.github.io/) is a proxy from PostgreSQL. It has issues around prepared statements mostly. More details on it's [FAQ](https://pgbouncer.github.io/faq.html).

### Batching & Pipelining
- jasync-sql does not support sending more than one query at a the same statement, and also not getting more than one result set.
- There is no support for pipelining: sending requests on the same connection simultaneously (also called multiplexing).
