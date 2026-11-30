:::{include} /_include/links.md
:::

(adbc-javascript)=

# ADBC with JavaScript

:::{rubric} About
:::

The [ADBC driver manager for Node.js] loads ADBC drivers and returns query
results as [Apache Arrow JS] tables and record batches. It runs on
server-side runtimes such as Node.js 22 or newer, not in the browser.

:::{rubric} Install
:::

:::{include} /connect/adbc/install-dropdown.md
:::

Install the ADBC driver manager and Apache Arrow.
```shell
npm install @apache-arrow/adbc-driver-manager apache-arrow
```

:::{rubric} Synopsis
:::

`example.mjs`
```javascript
import { AdbcDatabase } from "@apache-arrow/adbc-driver-manager";

// Connect to database.
const db = new AdbcDatabase({
  driver: "postgresql",
  databaseOptions: {
    uri: "postgresql://crate:crate@localhost:5432/?sslmode=disable",
  },
});
const connection = await db.connect();
const statement = await connection.createStatement();

// CrateDB does not support `COPY ... TO STDOUT`, so disable it.
statement.setOption("adbc.postgresql.use_copy", "false");

// Invoke basic query.
await statement.setSqlQuery("SELECT mountain, height FROM sys.summits ORDER BY height DESC LIMIT 3");
const reader = await statement.executeQuery();

// Display results.
for await (const batch of reader) {
  for (const row of batch) {
    console.log(row.toJSON());
  }
}

// Clean up.
await statement.close();
await connection.close();
await db.close();
```

:::{rubric} SSL connection
:::

:::{div}
Use the `sslmode=require` parameter, and replace username, password,
and hostname with values matching your environment.
Also use this variant to connect to [CrateDB Cloud].
:::

```javascript
uri: "postgresql://admin:password@testcluster.cratedb.net:5432/?sslmode=require",
```

:::{rubric} Example
:::

Create the file `example.mjs` including the synopsis code shared above, and
install the prerequisites as outlined above.

:::{include} ../_cratedb.md
:::
```shell
node example.mjs
```
```text
{ mountain: 'Mont Blanc', height: 4808 }
{ mountain: 'Monte Rosa', height: 4634 }
{ mountain: 'Dom', height: 4545 }
```


[ADBC driver manager for Node.js]: https://github.com/apache/arrow-adbc/tree/main/javascript
[Apache Arrow JS]: https://arrow.apache.org/js/
