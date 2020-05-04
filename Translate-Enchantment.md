To send the message "Enchant Silk Touch I and Luck III" use:
```java
Map<Enchantment, Integer> enchs = new LinkedHashMap<Enchantment, Integer>();
    enchs.put(Enchantment.SILK_TOUCH, 1);
    enchs.put(Enchantment.LUCK, 3);
localeManager.sendMessage(p, "Enchant <enchantment> I and <enchantment> III", enchs);
```

Note that levels do not automatically appear in the message at this time, but this may be added in a future release.

To translate an item with enchantments, see https://github.com/PikaMug/LocaleLib/wiki/Translate-Item-(Material)#with-enchantments