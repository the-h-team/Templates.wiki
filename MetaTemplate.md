# MetaTemplates and `SimpleMetaTemplate`
## Creating a MetaTemplate
The easiest way to produce a MetaTemplate is with the `SimpleMetaTemplate(@NotNull ItemStack)` constructor.
```java
// example item code
ItemStack myItem = new ItemStack(Material.PLAYER_HEAD);
SkullMeta meta = (SkullMeta) myItem.getItemMeta();
//noinspection ConstantConditions
meta.setOwningPlayer(player);
myItem.setItemMeta(meta);

// Making the MetaTemplate
SimpleMetaTemplate headMetaTemplate = new SimpleMetaTemplate(myItem);
```