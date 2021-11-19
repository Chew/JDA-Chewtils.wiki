Migrating from JDA-Utilities is super easy, barely an inconvenience. 

First, you'll need to add my repository:

Maven:

```xml
  <!-- Chew's Maven Repo for JDA-Chewtils -->
  <repository>
    <id>chew</id>
    <name>m2-chew</name>
    <url>https://m2.chew.pro/releases</url>
  </repository>
```

Gradle:

```groovy
repositories {
    mavenCentral() // for transitive dependencies
    // for JDA
    maven {
      name 'm2-dv8tion'
      url 'https://m2.dv8tion.net/releases'
    }
    // For JDA-Chewtils
    maven { url "https://m2.chew.pro/releases" }
}
```

If you're already using JDA-Utilities, you just need to change the Group and Artifact IDs. Otherwise, add them as shown.

```xml
  <dependency>
    <groupId>pw.chew</groupId>
    <artifactId>jda-chewtils</artifactId>
    <version>version</version>
    <scope>compile</scope>
    <type>pom</type>
  </dependency>
```

The "version" is ![github releases](https://img.shields.io/github/v/release/Chew/JDA-Chewtils) minus the "v".

As of now, no methods have been removed or modified in any breaking way, simply more features have been added. See [Features](Features) for a list of changes.