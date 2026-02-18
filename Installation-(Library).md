### Download

- [CurseForge Files](https://www.curseforge.com/hytale/mods/messagetags/files/all)
- [GitHub Releases](https://github.com/Koboo/hytale-messagetags/releases)
- [ModTale](https://modtale.net/mod/messagetags-d0e70919-7bf1-4123-ae43-2c4d85d549b5)
- [Maven Central](https://central.sonatype.com/artifact/eu.koboo/messagetags-api)

### Add Dependency

You don't have to add any **new repositories**! 
It's hosted on [maven central](https://central.sonatype.com/artifact/eu.koboo/messagetags-api/1.2.0).

**In gradle:** ``build.gradle.kts``
````kotlin
dependencies {
    compileOnly("eu.koboo:messagetags-api:1.2.0")
}
````

**In maven:** ``pom.xml``
```xml
<dependency>
    <groupId>eu.koboo</groupId>
    <artifactId>messagetags-api</artifactId>
    <version>1.2.0</version>
</dependency>
```