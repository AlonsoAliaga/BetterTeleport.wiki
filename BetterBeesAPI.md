# BetterBessAPI
BetterBessAPI can be used to make some checks easily.
## `com.alonsoaliaga.betterbees.api.BetterBeesAPI`
### Available methods
### `int getBeesAmount(@Nonnull Block block)`
+ Returns the amount of bees inside the block (If not a hive returns 0).
### `int getHoneyLevelAmount(@Nonnull Block block)`
+ Returns the honey level of the block (If not a hive returns 0).
### `int getBeesAmount(@Nonnull ItemStack itemStack)`
+ Returns the amount of bees inside the item (If not a hive returns 0).
### `int getHoneyLevelAmount(@Nonnull ItemStack itemStack)`
+ Returns the honey level inside the item (If not a hive returns 0).
### `Location getHiveLocation(@Nonnull Entity entity)`
+ Returns the location of the hive of the entity (If not a bee or not hive selected, returns null).
### `Location getFlowerLocation(@Nonnull Entity entity)`
+ Returns the location of the flower of the entity (If not a bee or not flower selected, returns null).
### `Location getHiveLocation(@Nonnull Bee bee)`
+ Returns the location of the hive of the entity (If not hive selected, returns null).
### `Location getFlowerLocation(@Nonnull Bee bee)`
+ Returns the location of the flower of the entity (If not flower selected, returns null).