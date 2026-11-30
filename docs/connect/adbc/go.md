:::{include} /_include/links.md
:::

(adbc-go)=

# ADBC with Go

:::{rubric} About
:::

The [ADBC driver manager for Go] loads ADBC drivers and returns query
results as [Apache Arrow Go] record batches. It uses cgo, so a C compiler
is required.

:::{rubric} Install
:::

:::{include} /connect/adbc/install-dropdown.md
:::

Create a Go module and add the ADBC driver manager.
```shell
go mod init example
go get github.com/apache/arrow-adbc/go/adbc/drivermgr
```

:::{rubric} Synopsis
:::

`main.go`
```go
package main

import (
	"context"
	"fmt"
	"log"

	"github.com/apache/arrow-adbc/go/adbc/drivermgr"
)

func main() {
	ctx := context.Background()

	// Connect to database.
	db, err := drivermgr.Driver{}.NewDatabase(map[string]string{
		"driver": "postgresql",
		"uri":    "postgresql://crate:crate@localhost:5432/?sslmode=disable",
	})
	if err != nil {
		log.Fatal(err)
	}
	defer db.Close()

	conn, err := db.Open(ctx)
	if err != nil {
		log.Fatal(err)
	}
	defer conn.Close()

	stmt, err := conn.NewStatement()
	if err != nil {
		log.Fatal(err)
	}
	defer stmt.Close()

	// CrateDB does not support `COPY ... TO STDOUT`, so disable it.
	if err := stmt.SetOption("adbc.postgresql.use_copy", "false"); err != nil {
		log.Fatal(err)
	}

	// Invoke basic query.
	if err := stmt.SetSqlQuery("SELECT mountain, height FROM sys.summits ORDER BY height DESC LIMIT 3"); err != nil {
		log.Fatal(err)
	}
	reader, _, err := stmt.ExecuteQuery(ctx)
	if err != nil {
		log.Fatal(err)
	}
	defer reader.Release()

	// Display results.
	for reader.Next() {
		fmt.Println(reader.RecordBatch())
	}
	if err := reader.Err(); err != nil {
		log.Fatal(err)
	}
}
```

:::{rubric} SSL connection
:::

:::{div}
Use the `sslmode=require` parameter, and replace username, password,
and hostname with values matching your environment.
Also use this variant to connect to [CrateDB Cloud].
:::

```go
"uri": "postgresql://admin:password@testcluster.cratedb.net:5432/?sslmode=require",
```

:::{rubric} Example
:::

Create the file `main.go` including the synopsis code shared above, and
install the prerequisites as outlined above.

:::{include} ../_cratedb.md
:::
```shell
go mod tidy
go run .
```
```text
record:
  schema:
  fields: 2
    - mountain: type=utf8, nullable
          metadata: ["POSTGRESQL:type": "varchar"]
    - height: type=int32, nullable
        metadata: ["POSTGRESQL:type": "int4"]
  rows: 3
  col[0][mountain]: ["Mont Blanc" "Monte Rosa" "Dom"]
  col[1][height]: [4808 4634 4545]
```


[ADBC driver manager for Go]: https://pkg.go.dev/github.com/apache/arrow-adbc/go/adbc/drivermgr
[Apache Arrow Go]: https://github.com/apache/arrow-go
