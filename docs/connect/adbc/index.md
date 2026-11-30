(adbc)=
(connect-adbc)=

# ADBC

:::{include} /_include/links.md
:::

:::{div} sd-text-muted
Connect to CrateDB with ADBC.
:::

:::{div}
[Arrow Database Connectivity (ADBC)][ADBC] is a set of APIs and libraries
for accessing databases using [Apache Arrow] data. Like ODBC and JDBC, it
defines a single API that works across many databases, but results come back
as columnar Arrow data instead of row by row. The application loads ADBC
drivers through an _ADBC driver manager_, which is available for many
programming languages.
:::

## Installation

:::{include} /connect/adbc/install.md
:::

## Examples

A few examples that demonstrate CrateDB connectivity with ADBC.
Each example uses the ADBC driver manager for the respective language,
loading the PostgreSQL driver installed with dbc.

:::{toctree}
:maxdepth: 1

C++ <cpp>
C# <csharp>
Go <go>
Java <java>
JavaScript <javascript>
Python <python>
R <r>
Ruby <ruby>
Rust <rust>
:::


[Apache Arrow]: https://arrow.apache.org/
