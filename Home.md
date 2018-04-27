# Add the library to your project classpath

## Using gradle

In your ``build.gradle`` file, add the sonatype repository : 
```groovy
repositories {
    maven {
        name = "sonatype"
        url = "https://oss.sonatype.org/content/repositories/snapshot"
    }
}
```

And add the library as a dependency : 
```groovy
dependencies {
    compile 'com.github.mffbrokenswing:broken-library:0.1.0-SNAPSHOT'
}
```

## Using Maven

Add the sonatype repository : 
```xml
<repository>
    <id>sonatype</id>
    <url>https://oss.sonatype.org/content/repositories/snapshot</url>
</repository>
```

And add the library as a dependency : 
```xml
<dependency>
    <groupId>com.github.mffbrokenswing</groupId>
    <artifactId>broken-library</artifactId>
    <version>0.1.0-SNAPSHOT</version>
</dependency>
```

## Content

What does provide this library ?

* [Notification system](https://github.com/MFFbrokenSwing/BrokenLib/wiki/Notifications-system)
* [Network wrapper](https://github.com/MFFbrokenSwing/BrokenLib/wiki/Network-Wrapper)