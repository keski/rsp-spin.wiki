# Quick Start

## Build jar
```
mvn clean compile assembly:single
```
## Maven dependency
Add a ```jitpack.io``` to your pom and add a reference to the latest RSP-SPIN release.

```
<repositories>
   <repository>
      <id>jitpack.io</id>
      <url>https://jitpack.io</url>
   </repository>
</repositories>

<dependencies>
   <dependency>
      <groupId>com.github.keski</groupId>
      <artifactId>rsp-spin</artifactId>
      <version>2.0.3</version>
   </dependency>
</dependencies>
```

## Gradle dependency
```
allprojects {
   repositories {
      maven { url "https://jitpack.io" }
   }
}

dependencies {
   compile 'com.github.keski:rsp-spin:2.0.3'
}
```

## More alternatives
See <https://jitpack.io/>
