# BetterTeleportAPI
BetterTeleportAPI can be used to make some checks easily.
## `com.alonsoaliaga.betterteleport.api.BetterTeleportAPI`
### Available methods
### `@Nullable` `ItemStack createTeleportScroll(boolean instant, int uses, int amount)`
+ Returns teleport scrolls based on information specified.
### `@Nullable` `ItemStack createTeleportScroll(boolean instant, int uses)`
+ Returns teleport scrolls based on information specified.
### `@Nullable` `ItemStack createTeleportScroll(boolean instant, String ignored, int amount)`
+ Returns teleport scrolls based on information specified.
### `@Nullable` `ItemStack createTeleportScroll(boolean instant, int amount, @Nonnull Location location)`
+ Returns teleport scrolls based on information specified.
### `@Nullable` `ItemStack createTeleportScroll(boolean instant, int uses, int amount, @Nonnull Location location)`
+ Returns teleport scrolls based on information specified.
### `boolean isTeleportScroll(@Nullable ItemStack itemStack)`
+ Returns if itemstack is teleport scroll.
### `boolean isInstantTeleportScroll(@Nullable ItemStack itemStack)`
+ Returns if itemstack is instant teleport scroll.
### `@Nullable` `TeleportScroll getTeleportInfo(@Nullable ItemStack itemStack)`
+ Returns TeleportScroll information about the itemstack. If item is null or not scroll returns null.
### `@Nonnull` ``
+ .