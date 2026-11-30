:::{include} /_include/links.md
:::

(adbc-java)=

# ADBC with Java

:::{rubric} About
:::

The [ADBC driver manager for Java] includes a JNI driver, which loads
native ADBC drivers such as the one installed with dbc, and returns query
results as [Apache Arrow Java] vectors.

:::{rubric} Install
:::

:::{include} /connect/adbc/install-dropdown.md
:::

Add the ADBC driver manager, the JNI driver, and an Arrow memory
allocator to your Maven project, as shown in the synopsis.

:::{rubric} Synopsis
:::

`pom.xml`
```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>

  <groupId>com.example</groupId>
  <artifactId>example</artifactId>
  <version>1.0-SNAPSHOT</version>

  <properties>
    <maven.compiler.release>17</maven.compiler.release>
    <adbc.version>0.25.0</adbc.version>
    <arrow.version>19.0.0</arrow.version>
  </properties>

  <dependencies>
    <dependency>
      <groupId>org.apache.arrow.adbc</groupId>
      <artifactId>adbc-driver-manager</artifactId>
      <version>${adbc.version}</version>
    </dependency>
    <dependency>
      <groupId>org.apache.arrow.adbc</groupId>
      <artifactId>adbc-driver-jni</artifactId>
      <version>${adbc.version}</version>
    </dependency>
    <dependency>
      <groupId>org.apache.arrow</groupId>
      <artifactId>arrow-memory-unsafe</artifactId>
      <version>${arrow.version}</version>
      <scope>runtime</scope>
    </dependency>
  </dependencies>
</project>
```
`src/main/java/Example.java`
```java
import org.apache.arrow.adbc.core.AdbcConnection;
import org.apache.arrow.adbc.core.AdbcDatabase;
import org.apache.arrow.adbc.core.AdbcStatement;
import org.apache.arrow.adbc.core.TypedKey;
import org.apache.arrow.adbc.driver.jni.JniDriver;
import org.apache.arrow.memory.BufferAllocator;
import org.apache.arrow.memory.RootAllocator;
import org.apache.arrow.vector.ipc.ArrowReader;

public class Example {
    public static void main(String[] args) throws Exception {
        try (BufferAllocator allocator = new RootAllocator();
             // Connect to database.
             AdbcDatabase database = new JniDriver(allocator).load()
                 .driver("postgresql")
                 .uri("postgresql://crate:crate@localhost:5432/?sslmode=disable")
                 .open();
             AdbcConnection connection = database.connect();
             AdbcStatement statement = connection.createStatement()) {

            // CrateDB does not support `COPY ... TO STDOUT`, so disable it.
            statement.setOption(new TypedKey<>("adbc.postgresql.use_copy", String.class), "false");

            // Invoke basic query.
            statement.setSqlQuery("SELECT mountain, height FROM sys.summits ORDER BY height DESC LIMIT 3");
            try (AdbcStatement.QueryResult result = statement.executeQuery()) {

                // Display results.
                ArrowReader reader = result.getReader();
                while (reader.loadNextBatch()) {
                    System.out.print(reader.getVectorSchemaRoot().contentToTSVString());
                }
            }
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

```java
.uri("postgresql://admin:password@testcluster.cratedb.net:5432/?sslmode=require")
```

:::{rubric} Example
:::

Create the files `pom.xml` and `src/main/java/Example.java` including the
synopsis code shared above, and install the prerequisites as outlined above.

:::{include} ../_cratedb.md
:::
Apache Arrow Java needs [access to `java.nio` internals][Arrow Java installation].
```shell
export MAVEN_OPTS="--add-opens=java.base/java.nio=ALL-UNNAMED --enable-native-access=ALL-UNNAMED"
mvn compile exec:java -Dexec.mainClass=Example
```
```text
mountain	height
Mont Blanc	4808
Monte Rosa	4634
Dom	4545
```


[ADBC driver manager for Java]: https://arrow.apache.org/adbc/current/java/index.html
[Apache Arrow Java]: https://arrow.apache.org/java/current/
[Arrow Java installation]: https://arrow.apache.org/java/current/install.html
