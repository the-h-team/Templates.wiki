# Templates
## Creating a new template
The easiest way to make new Templates from scratch is via the `Template.Builder` class.
```java
Template.Builder builder = new Template.Builder();
```
Let's start by going over its methods:
###### Getters
- `#getName` (Returns `@Nullable String`)
- `#getLore` (Returns `@Nullable String`)
- `#getCount` (Returns `@Nullable Integer`)

These methods return the current state of the builder; nulls indicate that the given property will not be configured.

###### Setters (all return the same builder object)
- `#setName(@Nullable String)`
- `#setLore(@Nullable String)`
- `#setCount(@Nullable Integer)`
- `#setEnchantments(@Nullable Map<String, Integer>)`
- `#setItemFlagsToAdd(@Nullable List<ItemFlag>)`
- `#setItemFlagsToRemove(@Nullable Map<ItemFlag>)`

These methods mutate the current state of the builder; nulls reflect that the setting of those properties will be skipped.

###### Miscellaneous
- `#build` (Returns an immutable `Template`.)

Completes the build process and returns an immutable Template as implemented by `SimpleTemplate`.

- `#copy` (Returns a new Builder.)

This process is effectively deep-copy; fields are merely copied but the structure of the builder is such that all field objects are immutable, removing the necessity to manually deep-copy collection contents.

- `#transformLore(Function<@Nullable String, @Nullable String>)` (Returns the builder.)

This method is designed to work alongside \#copy to allow for layers of item building; for instance, you can declare a Builder and set its lore to contain placeholders; \#copy this builder, and then on the new builder, call \#transformLore with a function that will calculate said placeholders.