Welcome to the stream-java wiki!

stream-java is a Java client for Stream.

The Stream's Java client comes with two different flavours, you should decide which one to drag into your project. Those two implementations differ according to the underlying library used to handle HTTP connections:

* **stream-repo-apache** uses Apache HttpClient and we recommend it for backend applications. Apache HttpClient is a mature, reliable and rock-solid HTTP library.
* **stream-repo-okhttp** uses Square's OkHttp which is lightweight, powerful and mobile-oriented HTTP library. We recommend it for mobile application.

### Setting it up

If you decide to go for the *Apache HttpClient* implementation, add the following dependency to your pom.xml:

```xml
<dependency>
    <groupId>io.getstream.client</groupId>
    <artifactId>stream-repo-apache</artifactId>
    <version>1.2.0</version>
</dependency>
```

or in your build.gradle:

```gradle
compile 'io.getstream.client:stream-repo-apache:1.2.0'
```

Instead, if you opted for the *OkHttp* implementation please add it to your pom.xml

```xml
<dependency>
    <groupId>io.getstream.client</groupId>
    <artifactId>stream-repo-okhttp</artifactId>
    <version>1.2.0</version>
</dependency>
```

or in your build.gradle:

```gradle
compile 'io.getstream.client:stream-repo-okhttp:1.2.0'
```

In case you want to download the artifact and put it manually into your project,
you can download it from [here](https://github.com/GetStream/stream-java/releases).

Snapshots of the development version are available in [Sonatype](https://oss.sonatype.org/content/repositories/snapshots/io/getstream/client/) snapshots repository.

***

It's now time to [write your first app!](Write your first app!)