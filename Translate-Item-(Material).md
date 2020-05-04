To send the message "I make Dirt look good", do the following:
```java
localeManager.sendMessage(p, "I make " + ChatColor.GREEN + "<item>" + ChatColor.RESET + " look good",
    Material.DIRT, (short) 0, null);
```

In English (US), this will appear as...

![I make Dirt look good](https://i.imgur.com/3TMNAib.png)

...but if the player is using Español (México), it will appear as...

![I make Tierra look good](https://i.imgur.com/Ue2PuvT.png)

Let's say you want Podzol instead of Dirt. On Minecraft 1.13 or above, do this:
```java
if (localeManager.isBelow113()) {
    localeManager.sendMessage(p, "I make <item> look good", Material.DIRT, (short) 1, null);
} else {
    localeManager.sendMessage(p, "I make <item> look good", Material.PODZOL, (short) 0, null);
}
```

Note the durability value of '1' for older versions of Minecraft, rather than '0' for newer ones.

### With Enchantments

For an item with enchantments, like "A Diamond Sword with Impaling V", try this:
```java
Map<Enchantment, Integer> ench = new LinkedHashMap<Enchantment, Integer>();
        ench.put(Enchantment.IMPALING, 5);
        localeManager.sendMessage(p, "A <item> with <enchantment> V", Material.DIAMOND_SWORD, (short) 0, ench);
```

Note that levels do not automatically appear in the message at this time, but this may be added in a future release.