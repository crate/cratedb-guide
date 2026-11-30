:::{include} /_include/links.md
:::

(adbc-csharp)=

# ADBC with C#

:::{rubric} About
:::

The [Apache.Arrow.Adbc] NuGet package includes the ADBC driver manager for
.NET. It loads ADBC drivers and returns query results as
[Apache Arrow for .NET] record batches.

:::{rubric} Install
:::

:::{include} /connect/adbc/install-dropdown.md
:::

:::{rubric} Synopsis
:::

`example.csproj`
```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net8.0</TargetFramework>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Apache.Arrow.Adbc" Version="1.*" />
  </ItemGroup>

</Project>
```
`example.cs`
```csharp
using System;
using System.Collections.Generic;
using Apache.Arrow;
using Apache.Arrow.Adbc;
using Apache.Arrow.Adbc.DriverManager;

// Connect to database.
using var driver = AdbcDriverManager.FindLoadDriver("postgresql");
using var database = driver.Open(new Dictionary<string, string>
{
    ["uri"] = "postgresql://crate:crate@localhost:5432/?sslmode=disable",
});
using var connection = database.Connect(null);
using var statement = connection.CreateStatement();

// CrateDB does not support `COPY ... TO STDOUT`, so disable it.
statement.SetOption("adbc.postgresql.use_copy", "false");

// Invoke basic query.
statement.SqlQuery = "SELECT mountain, height FROM sys.summits ORDER BY height DESC LIMIT 3";
QueryResult result = statement.ExecuteQuery();

// Display results.
using var stream = result.Stream!;
while (await stream.ReadNextRecordBatchAsync() is RecordBatch batch)
{
    using (batch)
    {
        var mountain = (StringArray)batch.Column("mountain");
        var height = (Int32Array)batch.Column("height");
        for (int i = 0; i < batch.Length; i++)
        {
            Console.WriteLine($"{mountain.GetString(i)}: {height.GetValue(i)}");
        }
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

```csharp
["uri"] = "postgresql://admin:password@testcluster.cratedb.net:5432/?sslmode=require",
```

:::{rubric} Example
:::

Create the files `example.csproj` and `example.cs` including the synopsis code
shared above, and install the prerequisites as outlined above.

:::{include} ../_cratedb.md
:::
```shell
dotnet run
```
```text
Mont Blanc: 4808
Monte Rosa: 4634
Dom: 4545
```


[Apache Arrow for .NET]: https://github.com/apache/arrow-dotnet
[Apache.Arrow.Adbc]: https://www.nuget.org/packages/Apache.Arrow.Adbc
