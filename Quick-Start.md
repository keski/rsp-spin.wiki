# Quick Start

## Manually
Download the code, build jar and include in your Java classpath.

## Maven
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
      <version>2.0.0</version>
   </dependency>
</dependencies>
```

## Gradle
```
allprojects {
   repositories {
      maven { url "https://jitpack.io" }
   }
}

dependencies {
   compile 'com.github.keski:rsp-spin:2.0.0'
}
```

## More alternatives
See <https://jitpack.io/>
