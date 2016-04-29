# Installation

JDA-Player requires multiple utilities and imports both in your java project and in your root folder after you build it.
First of all you have to import the latest JDA-Player build, you can choose between Gradle, Maven or a common jar.


## Imports

Gradle:
```groovy
repositories {
    jcenter()
}

dependencies {
    compile 'net.dv8tion:jda-player:0.2.1_1'
    compile 'net.dv8tion:JDA:2.0.0_251'
}
```

Maven:
```xml
<dependency>
    <groupId>net.dv8tion</groupId>
    <artifactId>jda-player</artifactId>
    <version>0.2.1_1</version>
</dependency>
<dependency>
    <groupId>net.dv8tion</groupId>
    <artifactId>JDA</artifactId>
    <version>2.0.0_251</version>
</dependency>

<repository>
    <id>jcenter</id>
    <name>jcenter-bintray</name>
    <url>http://jcenter.bintray.com</url>
</repository>
```

Jar:
[Download Project](http://ci.dv8tion.net/job/JDA-Player/)


## External dependencies

JDA-Player utilizes a python **script** called youtube-dl to download audio sources from youtube or soundcloud.
For that you have to make sure that you have the correct version of youtube-dl:

**DON'T DOWNLOAD THE WINDOW EXE, click on the big version number download!**
![Correct Download](http://i.imgur.com/8SFahXv.png)

You can get youtube-dl [HERE](https://rg3.github.io/youtube-dl/download.html).<br/>
For youtube-dl to work, you also need to install python itself (linux should have it preinstalled): [Python Website](https://www.python.org/)

[FFmpeg and FFprobe](https://ffmpeg.zeranoe.com/builds/) are also very important dependencies of which you need the **static version** for your individual OS.

## Resulting folder

![](http://i.imgur.com/aVoQBVq.png)