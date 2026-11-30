---
orphan: true
---

:::{include} /connect/adbc/links.md
:::

:::{div}
CrateDB uses the [ADBC PostgreSQL driver], which connects through the
[CrateDB PostgreSQL interface].
Install the driver with [dbc]:
:::

```shell
dbc install postgresql
```

:::{important}
By default, the ADBC PostgreSQL driver runs queries with
`COPY (...) TO STDOUT`, which CrateDB does not support. Turn this off by
setting the statement option `adbc.postgresql.use_copy` to `false`, as
shown in all examples.
:::
