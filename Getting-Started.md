To use this library, either add the LocaleLib jar to your Java build path or add it as a Maven dependency via Jitpack:
```
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
```
```
<dependency>
    <groupId>com.github.PikaMug</groupId>
    <artifactId>LocaleLib</artifactId>
    <version>1.1</version>
</dependency>
```

Then, add LocaleLib as a dependency (or soft-dependency, if you can live without it) to your plugin.yml file:
```yaml
depend: [LocaleLib]
```

Next, you'll need a reference to LocaleManager. Just add the following in your onEnable() method:
```java
private LocaleManager localeManager;

@Override
public void onEnable() {
   LocaleLib localeLib = (LocaleLib) getServer().getPluginManager().getPlugin("LocaleLib");
   localeManager = LocaleLib.getLocaleManager();
}
```

Lastly, you'll want to decide which message command to use (but first, get your player - here's one way to do it):
```java
org.bukkit.entity.Player p = Bukkit.getPlayer("PikaMug");
```