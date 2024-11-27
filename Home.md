Welcome to the Consul API wiki!

This project is forked from the original [project](https://github.com/Ecwid/consul-api) and modified for the following:
* Upgraded Apache HTTP Client 4.x to 5.x
* Migrated from GSON to Jackson

## How to use this package

### Maven
Add the following section to the `repositories` section of your `pom.xml`
```xml
        <repository>
          <id>github</id>
          <url>https://maven.pkg.github.com/jon5477/consul-api</url>
        </repository>
```
Then add the dependency:
```xml
<dependency>
  <groupId>com.ecwid.consul</groupId>
  <artifactId>consul-api</artifactId>
  <version>1.4.6</version>
</dependency>
```

### Gradle
Add the following to your `build.gradle` file
```groovy
    repositories {
        maven {
            name = "GitHubPackages"
            url = uri("https://maven.pkg.github.com/jon5477/consul-api")
        }
    }
```
Then add the depedency:
```groovy
compile "com.ecwid.consul:consul-api:1.4.6"
```
