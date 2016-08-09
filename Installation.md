# Installation

JDA-Player requires multiple utilities and imports both in your java project and in your root folder after you build it.
First of all you have to import the latest JDA-Player build, you can choose between Gradle, Maven or a common jar.


## Imports

*Please note that you have to fill in the corresponding version of each project if you choose Gradle/Maven below.*

### JDA

Gradle:
```groovy
repositories {
    jcenter()
}

dependencies {
    compile 'net.dv8tion:jda-player:X.X.X_XXX'
    compile 'net.dv8tion:JDA:Y.Y.Y_YYY'
}
```

Maven:
```xml
<dependencies>
    <dependency>
        <groupId>net.dv8tion</groupId>
        <artifactId>jda-player</artifactId>
        <version>X.X.X_XXX</version>
    </dependency>
    <dependency>
        <groupId>net.dv8tion</groupId>
        <artifactId>JDA</artifactId>
        <version>Y.Y.Y_YYY</version>
    </dependency>
</dependencies>

<repositories>
    <repository>
        <id>jcenter</id>
        <name>jcenter-bintray</name>
        <url>http://jcenter.bintray.com</url>
    </repository>
</repositories>
```

### Discord4J

Gradle:
```groovy
repositories {
    jcenter()
    maven {
         url 'https://jitpack.io'
    }
}

dependencies {
    compile 'net.dv8tion:d4j-player:X.X.X_XXX'
    compile "com.github.austinv11:Discord4j:X.X.X"
}
```

Maven:
```xml
<dependencies>
    <dependency>
        <groupId>net.dv8tion</groupId>
        <artifactId>d4j-player</artifactId>
        <version>X.X.X_XXX</version>
    </dependency>
    <dependency>
        <groupId>com.github.austinv11</groupId>
        <artifactId>Discord4j</artifactId>
        <version>Y.Y.Y_YYY</version>
    </dependency>
</dependencies>

<repositories>
    <repository>
        <id>jcenter</id>
        <name>jcenter-bintray</name>
        <url>http://jcenter.bintray.com</url>
    </repository>
    <repository>
        <id>jitpack</id>
        <name>jitpack-center</name>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
```

Jar:
[Download Project](http://ci.dv8tion.net/job/JDA-Player/)


## External dependencies

JDA-Player utilizes a python **script** called youtube-dl to download audio sources from youtube or soundcloud.
For that you have to make sure that you have the correct version of youtube-dl:

**DON'T DOWNLOAD THE WINDOWS EXE, click on the big version number download!**
![Correct Download](http://i.imgur.com/8SFahXv.png)

You can get youtube-dl [HERE](https://rg3.github.io/youtube-dl/download.html).<br/>
For youtube-dl to work, you also need to install python itself (linux should have it preinstalled): [Python Website](https://www.python.org/)

[FFmpeg and FFprobe](https://ffmpeg.org/) are also very important dependencies of which you need the **static version** for your individual OS.
* [Windows](https://ffmpeg.zeranoe.com/builds/)
* [OS X](http://www.ffmpegmac.net/)
* [Linux](http://johnvansickle.com/ffmpeg/)

## Resulting folder

![](http://i.imgur.com/aVoQBVq.png)