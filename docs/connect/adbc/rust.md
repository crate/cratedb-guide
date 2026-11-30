:::{include} /_include/links.md
:::

(adbc-rust)=

# ADBC with Rust

:::{rubric} About
:::

The [adbc_driver_manager] crate loads ADBC drivers that implement the
[adbc_core] API and returns query results as [Apache Arrow Rust] record
batches.

:::{rubric} Install
:::

:::{include} /connect/adbc/install-dropdown.md
:::

Create a Rust project and add the ADBC crates, plus `arrow-cast` for
printing results.
```shell
cargo new example
cd example
cargo add adbc_core adbc_driver_manager
cargo add arrow-cast --features prettyprint
```

:::{rubric} Synopsis
:::

`src/main.rs`
```rust
use adbc_core::{
    options::{AdbcVersion, OptionDatabase, OptionValue},
    Connection, Database, Driver, Optionable, Statement, LOAD_FLAG_DEFAULT,
};
use adbc_driver_manager::ManagedDriver;
use arrow_cast::pretty::print_batches;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Connect to database.
    let mut driver = ManagedDriver::load_from_name(
        "postgresql",
        None,
        AdbcVersion::default(),
        LOAD_FLAG_DEFAULT,
        None,
    )?;
    let database = driver.new_database_with_opts([(
        OptionDatabase::Uri,
        OptionValue::from("postgresql://crate:crate@localhost:5432/?sslmode=disable"),
    )])?;
    let mut connection = database.new_connection()?;
    let mut statement = connection.new_statement()?;

    // CrateDB does not support `COPY ... TO STDOUT`, so disable it.
    statement.set_option("adbc.postgresql.use_copy".into(), "false".into())?;

    // Invoke basic query.
    statement.set_sql_query("SELECT mountain, height FROM sys.summits ORDER BY height DESC LIMIT 3")?;
    let reader = statement.execute()?;

    // Display results.
    let batches = reader.collect::<Result<Vec<_>, _>>()?;
    print_batches(&batches)?;

    Ok(())
}
```

:::{rubric} SSL connection
:::

:::{div}
Use the `sslmode=require` parameter, and replace username, password,
and hostname with values matching your environment.
Also use this variant to connect to [CrateDB Cloud].
:::

```rust
OptionValue::from("postgresql://admin:password@testcluster.cratedb.net:5432/?sslmode=require"),
```

:::{rubric} Example
:::

Replace `src/main.rs` with the synopsis code shared above, and install the
prerequisites as outlined above.

:::{include} ../_cratedb.md
:::
```shell
cargo run
```
```text
+------------+--------+
| mountain   | height |
+------------+--------+
| Mont Blanc | 4808   |
| Monte Rosa | 4634   |
| Dom        | 4545   |
+------------+--------+
```


[adbc_core]: https://docs.rs/adbc_core
[adbc_driver_manager]: https://docs.rs/adbc_driver_manager
[Apache Arrow Rust]: https://docs.rs/arrow
