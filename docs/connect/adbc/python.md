:::{include} /_include/links.md
:::

(adbc-python)=

# ADBC with Python

:::{rubric} About
:::

The [ADBC driver manager for Python] loads ADBC drivers and exposes them
through the [DB API 2.0] interface, with extensions for fetching results
as [PyArrow] tables.

:::{rubric} Install
:::

:::{include} /connect/adbc/install-dropdown.md
:::

Install the ADBC driver manager and PyArrow.
```shell
pip install --upgrade adbc-driver-manager pyarrow
```

:::{rubric} Synopsis
:::

`example.py`
```python
from adbc_driver_manager import dbapi

# Connect to database.
with dbapi.connect(
    driver="postgresql",
    db_kwargs={"uri": "postgresql://crate:crate@localhost:5432/?sslmode=disable"},
) as conn:
    with conn.cursor() as cursor:
        # CrateDB does not support `COPY ... TO STDOUT`, so disable it.
        cursor.adbc_statement.set_options(**{"adbc.postgresql.use_copy": "false"})

        # Invoke basic query.
        cursor.execute("SELECT mountain, height FROM sys.summits ORDER BY height DESC LIMIT 3")

        # Display results.
        print(cursor.fetch_arrow_table())
```

:::{rubric} SSL connection
:::

:::{div}
Use the `sslmode=require` parameter, and replace username, password,
and hostname with values matching your environment.
Also use this variant to connect to [CrateDB Cloud].
:::

```python
db_kwargs={"uri": "postgresql://admin:password@testcluster.cratedb.net:5432/?sslmode=require"}
```

:::{rubric} Example
:::

Create the file `example.py` including the synopsis code shared above, and
install the prerequisites as outlined above.

:::{include} ../_cratedb.md
:::
```shell
python example.py
```
```text
pyarrow.Table
mountain: string
height: int32
----
mountain: [["Mont Blanc","Monte Rosa","Dom"]]
height: [[4808,4634,4545]]
```


[ADBC driver manager for Python]: https://arrow.apache.org/adbc/current/python/driver_manager.html
[DB API 2.0]: https://peps.python.org/pep-0249/
[PyArrow]: https://arrow.apache.org/docs/python/
