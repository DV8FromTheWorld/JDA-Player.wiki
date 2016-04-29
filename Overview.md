# JDA-Player

JDA-Player is a music player implementation for the [Java Discord Api (JDA)](https://github.com/DV8FromTheWorld/JDA) which provides functionality to stream audio to a Discord VoiceChannel.
It provides functionality to do this from both local files (LocalSource) and from remote sources like Youtube and Soundcloud (RemoteSource).
It uses [Youtube-dl](https://rg3.github.io/youtube-dl/download.html) for remote resource downloading, a combination of Youtube-dl and FFprobe for info gathering, and FFmpeg for audio encoding/decoding and general processing.

## Wiki/Examples

We provide a small set of examples in the [Repository's Wiki](https://github.com/DV8FromTheWorld/JDA-Player/wiki).
If you need further help you can join the [Discord Guild](https://discordapp.com/invite/0hMr4ce0tIk3pSjp) to ask any possible questions.

## Dependencies

This project **requires**:
* Java 8
* JDA
* Python 2.7/2.8/3.4+
* FFmpeg
* FFprobe
* Youtube-dl

## Installation

Jar:
[Download Project](http://ci.dv8tion.net/job/JDA-Player/)

Maven:
```xml
<dependency>
    <groupId>net.dv8tion</groupId>
    <artifactId>jda-player</artifactId>
    <version>X.X.X_XXX</version>
</dependency>

<repository>
    <id>jcenter</id>
    <name>jcenter-bintray</name>
    <url>http://jcenter.bintray.com</url>
</repository>
```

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