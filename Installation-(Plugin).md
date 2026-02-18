### Downloads:

- [CurseForge Files](https://www.curseforge.com/hytale/mods/messagetags/files/all)
- [GitHub Releases](https://github.com/Koboo/hytale-messagetags/releases)
- [ModTale](https://modtale.net/mod/messagetags-d0e70919-7bf1-4123-ae43-2c4d85d549b5)

### Add the dependency

You don't have to add any **new repositories**! 
It's hosted on [maven central](https://central.sonatype.com/artifact/eu.koboo/messagetags-plugin/1.2.0).

** In gradle:**
````kotlin
dependencies {
    compileOnly("eu.koboo:messagetags-plugin:1.2.0")
}
````

**In maven:**
```xml
<dependency>
    <groupId>eu.koboo</groupId>
    <artifactId>messagetags-plugin</artifactId>
    <version>1.2.0</version>
</dependency>
```