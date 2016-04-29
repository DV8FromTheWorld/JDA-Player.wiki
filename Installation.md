# Installation

## Important

For Youtube-dl: **DON'T DOWNLOAD THE WINDOW EXE, click on the big version number download!**
![](http://i.imgur.com/8SFahXv.png)

Jar:
[Download Project](http://ci.dv8tion.net/job/JDA-Player/)

Maven:
```xml
<dependency>
    <groupId>net.dv8tion</groupId>
    <artifactId>jda-player</artifactId>
    <version>0.2.1_1</version>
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
    compile 'net.dv8tion:jda-player:0.2.1_1'
    compile 'net.dv8tion:JDA:2.0.0_251'
}
```