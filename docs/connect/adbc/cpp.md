:::{include} /_include/links.md
:::

(adbc-cpp)=

# ADBC with C++

:::{rubric} About
:::

The [ADBC driver manager for C/C++] implements the ADBC C API and loads
ADBC drivers at runtime. This example uses [Apache Arrow C++] to display
the query results.

:::{rubric} Install
:::

:::{include} /connect/adbc/install-dropdown.md
:::

Install the ADBC driver manager and Apache Arrow C++, for example using
Homebrew or conda. See [installing a driver manager] for more options.
```shell
brew install apache-arrow-adbc apache-arrow
```
```shell
conda install -c conda-forge libadbc-driver-manager libarrow
```

:::{rubric} Synopsis
:::

`CMakeLists.txt`
```cmake
cmake_minimum_required(VERSION 3.16)
project(example LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)

find_package(AdbcDriverManager REQUIRED)
find_package(Arrow REQUIRED)

add_executable(example example.cc)
target_link_libraries(example PRIVATE AdbcDriverManager::adbc_driver_manager_shared Arrow::arrow_shared)
```
`example.cc`
```cpp
#include <cstdlib>
#include <iostream>

#include <arrow-adbc/adbc.h>
#include <arrow-adbc/adbc_driver_manager.h>
#include <arrow/c/bridge.h>
#include <arrow/api.h>

// Exit with a message if an ADBC call fails.
void check(AdbcStatusCode status, AdbcError* error) {
  if (status != ADBC_STATUS_OK) {
    std::cerr << (error->message ? error->message : "ADBC error") << std::endl;
    if (error->release) error->release(error);
    std::exit(1);
  }
}

int main() {
  AdbcError error = {};

  // Connect to database.
  AdbcDatabase database = {};
  check(AdbcDatabaseNew(&database, &error), &error);
  check(AdbcDriverManagerDatabaseSetLoadFlags(&database, ADBC_LOAD_FLAG_DEFAULT, &error), &error);
  check(AdbcDatabaseSetOption(&database, "driver", "postgresql", &error), &error);
  check(AdbcDatabaseSetOption(&database, "uri",
                              "postgresql://crate:crate@localhost:5432/?sslmode=disable",
                              &error), &error);
  check(AdbcDatabaseInit(&database, &error), &error);

  AdbcConnection connection = {};
  check(AdbcConnectionNew(&connection, &error), &error);
  check(AdbcConnectionInit(&connection, &database, &error), &error);

  AdbcStatement statement = {};
  check(AdbcStatementNew(&connection, &statement, &error), &error);

  // CrateDB does not support `COPY ... TO STDOUT`, so disable it.
  check(AdbcStatementSetOption(&statement, "adbc.postgresql.use_copy", "false", &error), &error);

  // Invoke basic query.
  check(AdbcStatementSetSqlQuery(
            &statement,
            "SELECT mountain, height FROM sys.summits ORDER BY height DESC LIMIT 3",
            &error), &error);
  ArrowArrayStream stream = {};
  check(AdbcStatementExecuteQuery(&statement, &stream, nullptr, &error), &error);

  // Display results.
  auto table = arrow::ImportRecordBatchReader(&stream).ValueOrDie()->ToTable().ValueOrDie();
  std::cout << table->ToString() << std::endl;

  // Clean up.
  check(AdbcStatementRelease(&statement, &error), &error);
  check(AdbcConnectionRelease(&connection, &error), &error);
  check(AdbcDatabaseRelease(&database, &error), &error);
  return 0;
}
```

:::{rubric} SSL connection
:::

:::{div}
Use the `sslmode=require` parameter, and replace username, password,
and hostname with values matching your environment.
Also use this variant to connect to [CrateDB Cloud].
:::

```cpp
check(AdbcDatabaseSetOption(&database, "uri",
                            "postgresql://admin:password@testcluster.cratedb.net:5432/?sslmode=require",
                            &error), &error);
```

:::{rubric} Example
:::

Create the files `CMakeLists.txt` and `example.cc` including the synopsis
code shared above, and install the prerequisites as outlined above.

:::{include} ../_cratedb.md
:::
```shell
cmake -S . -B build
cmake --build build
./build/example
```
```text
mountain: string
  -- field metadata --
  POSTGRESQL:type: 'varchar'
height: int32
  -- field metadata --
  POSTGRESQL:type: 'int4'
----
mountain:
  [
    [
      "Mont Blanc",
      "Monte Rosa",
      "Dom"
    ]
  ]
height:
  [
    [
      4808,
      4634,
      4545
    ]
  ]
```


[ADBC driver manager for C/C++]: https://arrow.apache.org/adbc/current/cpp/driver_manager.html
[Apache Arrow C++]: https://arrow.apache.org/docs/cpp/
[installing a driver manager]: https://docs.columnar.tech/dbc/guides/driver_manager/
