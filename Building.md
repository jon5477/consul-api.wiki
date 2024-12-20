# Building
Building from sources requires the following:
* Java 17 - We suggest using [Eclipse Temurin](https://adoptium.net/temurin/releases/) as this is what we use
* [Maven](https://maven.apache.org/) 3.6.3 or later - Latest version is preferred

## Steps to build
1. Checkout sources from source-control
2. Run the following command to build and install the dependency into your local Maven repository:
```
mvn install -T 1C
```
