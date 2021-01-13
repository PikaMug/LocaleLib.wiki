To send the message "Enchant Silk Touch I and Luck III" use (`p` is the Player):
```java
Map<Enchantment, Integer> enchs = new LinkedHashMap<Enchantment, Integer>();
    enchs.put(Enchantment.SILK_TOUCH, 1);
    enchs.put(Enchantment.LUCK, 3);
localeManager.sendMessage(p, "Enchant <enchantment> <level> and <enchantment> <level>", enchs);
```

To translate an item with enchantments, see https://github.com/PikaMug/LocaleLib/wiki/Translate-item-(Material)#with-enchantments