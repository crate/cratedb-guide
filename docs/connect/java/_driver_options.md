---
orphan: true
---
Choose one of two JDBC drivers:

- {ref}`cratedb-jdbc` — `jdbc:crate://`
- {ref}`postgresql-jdbc` — `jdbc:postgresql://`

Use the CrateDB JDBC driver with CrateDB 6.0 and later. It reads the
database schema (tables, columns, primary keys), returns `OBJECT` columns
as a Java `Map`, and treats `rollback()` as a no-op, because CrateDB has no
`ROLLBACK` statement. Tools that pick their CrateDB support from the
connection URL need this driver. For example, the JDBC catalog of Apache
Flink uses its CrateDB dialect only for `jdbc:crate://` URLs.
For CrateDB 5.x, use version 2.7.0 of the CrateDB JDBC driver.

Use the PostgreSQL JDBC driver when a tool requires it. For example, jOOQ
and Flyway pick their PostgreSQL support from the `jdbc:postgresql://` URL
and do not recognize `jdbc:crate://`.

:::{note}
PostgreSQL JDBC 42.7.15 cannot read the database schema from CrateDB, see
[crate#20837](https://github.com/crate/crate/issues/20837). Tools that list
tables and columns through this driver need version 42.7.14.
:::

The {ref}`CrateDB JDBC internals <crate-jdbc:internals>` page includes more information
about compatibility and differences between the two driver variants,
and more details about the CrateDB JDBC Driver.
