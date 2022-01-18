Using maven to download the dependencies.

## Maven Pom Configurations
Available maven pom configurations.

### Latest Version
<a href="https://search.maven.org/artifact/com.vertispan.webdriver.gwt/gwt-driver">Find the latest versions available</a>

### Release
A release is not available yet. 

### Snapshots
1. Add the `repository` xml to the project pom. 
2. Add the `dependency` xml to the project pom.

```xml
<repositories>
    <repository>
        <id>sonatype.snapshots</id>
        <name>Sonatype snapshot repository</name>
        <url>https://oss.sonatype.org/content/repositories/snapshots/</url>
        <layout>default</layout>
    </repository>
</repositories>
```

```xml
<dependency>
  <groupId>com.vertispan.webdriver.gwt</groupId>
  <artifactId>gwt-driver</artifactId>
  <version>0.1.0</version>
</dependency>
```

### Source Install
1. Clone this project. 
2. Run `mvn clean install` in the project directory. 
3. Add the `dependency` xml to the project pom. 

```xml
<dependency>
  <groupId>com.vertispan.webdriver.gwt</groupId>
  <artifactId>gwt-driver</artifactId>
  <version>0.1.0</version>
</dependency>
```