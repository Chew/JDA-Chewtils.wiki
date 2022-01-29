What is the compatibility with the JDA / JDA-Chewtils versions?

It's quite simple:

|                  | JDA 4 | JDA 5 |
|------------------|-------|-------|
| **Chewtils 1.x** | ✅    | ❌     |
| **Chewtils 2.x** | ❌    | ✅     |

Because Chewtils 2.0 is still a SNAPSHOT, you must install it from the snapshot repo:

```xml
        <repository>
            <id>chew-m2-snapshots</id>
            <url>https://m2.chew.pro/snapshots/</url>
        </repository>
```
```xml
        <dependency>
            <groupId>pw.chew</groupId>
            <artifactId>jda-chewtils</artifactId>
            <version>2.0-SNAPSHOT</version>
            <scope>compile</scope>
            <type>pom</type>
        </dependency>
```

If you already have a 1.x version, simply change `/releases` to `/snapshots` in the <url> and `1.x` to `2.0-SNAPSHOT`. Make sure to update JDA as well!

**Keep in mind, there may be breaking changes! They are documented [on the Breaking Changes page](https://github.com/Chew/JDA-Chewtils/wiki/Breaking-Changes-in-JDA-Chewtils-2.0)**