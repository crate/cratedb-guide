:::{include} /_include/links.md
:::

(adbc-ruby)=

# ADBC with Ruby

:::{rubric} About
:::

The [red-adbc] gem provides the ADBC driver manager for Ruby. It loads ADBC
drivers and returns query results as [Red Arrow] tables.

:::{rubric} Install
:::

:::{include} /connect/adbc/install-dropdown.md
:::

Install the ADBC driver manager. [rubygems-requirements-system] installs
the required system libraries, such as ADBC GLib, automatically.
```shell
gem install rubygems-requirements-system
gem install red-adbc
```

:::{rubric} Synopsis
:::

`example.rb`
```ruby
require "adbc"

# Connect to database.
ADBC::Database.open(driver: "postgresql",
                    uri: "postgresql://crate:crate@localhost:5432/?sslmode=disable") do |database|
  database.connect do |connection|
    connection.open_statement do |statement|
      # CrateDB does not support `COPY ... TO STDOUT`, so disable it.
      statement.set_option("adbc.postgresql.use_copy", "false")

      # Invoke basic query.
      statement.sql_query = "SELECT mountain, height FROM sys.summits ORDER BY height DESC LIMIT 3"
      table, = statement.execute

      # Display results.
      puts table
    end
  end
end
```

:::{rubric} SSL connection
:::

:::{div}
Use the `sslmode=require` parameter, and replace username, password,
and hostname with values matching your environment.
Also use this variant to connect to [CrateDB Cloud].
:::

```ruby
uri: "postgresql://admin:password@testcluster.cratedb.net:5432/?sslmode=require"
```

:::{rubric} Example
:::

Create the file `example.rb` including the synopsis code shared above, and
install the prerequisites as outlined above.

:::{include} ../_cratedb.md
:::
```shell
ruby example.rb
```
```text
	mountain	 height
	  (utf8)	(int32)
0	Mont Blanc	   4808
1	Monte Rosa	   4634
2	Dom     	   4545
```


[red-adbc]: https://rubygems.org/gems/red-adbc
[Red Arrow]: https://rubygems.org/gems/red-arrow
[rubygems-requirements-system]: https://rubygems.org/gems/rubygems-requirements-system
