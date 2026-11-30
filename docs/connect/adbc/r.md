:::{include} /_include/links.md
:::

(adbc-r)=

# ADBC with R

:::{rubric} About
:::

The [adbcdrivermanager] package loads ADBC drivers and returns query
results as [nanoarrow] streams, which convert to R data frames.

:::{rubric} Install
:::

:::{include} /connect/adbc/install-dropdown.md
:::

Install the ADBC driver manager.
```r
install.packages("adbcdrivermanager")
```

:::{rubric} Synopsis
:::

`example.R`
```r
library(adbcdrivermanager)

# Connect to database.
drv <- adbc_driver("postgresql")
db <- adbc_database_init(drv, uri = "postgresql://crate:crate@localhost:5432/?sslmode=disable")
con <- adbc_connection_init(db)

# CrateDB does not support `COPY ... TO STDOUT`, so disable it.
stmt <- adbc_statement_init(con, adbc.postgresql.use_copy = "false")

# Invoke basic query.
adbc_statement_set_sql_query(stmt, "SELECT mountain, height FROM sys.summits ORDER BY height DESC LIMIT 3")
stream <- nanoarrow::nanoarrow_allocate_array_stream()
invisible(adbc_statement_execute_query(stmt, stream))

# Display results.
print(as.data.frame(stream))

# Clean up.
adbc_statement_release(stmt)
adbc_connection_release(con)
adbc_database_release(db)
```

:::{rubric} SSL connection
:::

:::{div}
Use the `sslmode=require` parameter, and replace username, password,
and hostname with values matching your environment.
Also use this variant to connect to [CrateDB Cloud].
:::

```r
db <- adbc_database_init(drv, uri = "postgresql://admin:password@testcluster.cratedb.net:5432/?sslmode=require")
```

:::{rubric} Example
:::

Create the file `example.R` including the synopsis code shared above, and
install the prerequisites as outlined above.

:::{include} ../_cratedb.md
:::
```shell
Rscript example.R
```
```text
    mountain height
1 Mont Blanc   4808
2 Monte Rosa   4634
3        Dom   4545
```


[adbcdrivermanager]: https://arrow.apache.org/adbc/current/r/adbcdrivermanager/
[nanoarrow]: https://arrow.apache.org/nanoarrow/
