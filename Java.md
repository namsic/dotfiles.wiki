# Run a single test

```sh
mvn test -Dtest=TestCircle#xyz
```

# Use local project in maven

1. Edit `pom.xml` and install

```xml
<groupId>com.example</groupId>
<artifactId>my-lib</artifactId>
<version>0.1.999-SNAPSHOT</version>
```
```sh
mvn clean install # ~/.m2/repository/com/example/my-lib/0.1.999-SNAPSHOT/...
# or
mvn install -Dmaven.repo.local=/custom/path/.m2/repository
```

2. Use local dependency
```xml
<dependencies>
    <dependency>
        <groupId>com.example</groupId>
        <artifactId>my-lib</artifactId>
        <version>0.1.999-SNAPSHOT</version>
    </dependency>
</dependencies>
```
```sh
mvn clean package # ~/.m2/repository/com/example/my-lib/0.1.999-SNAPSHOT/...
# or
mvn package -Dmaven.repo.local=/custom/path/.m2/repository
```
