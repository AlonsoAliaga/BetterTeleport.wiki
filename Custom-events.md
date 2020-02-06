The plugin adds new events that can be used by any developer in a custom plugin to modify results, items, etc..
# ScrollLocationSaveEvent
## Description
Event fired when a scroll is written with a location. Can be called when using a normal or instant scroll. This is NOT fired when using the api to create a scroll with a location selected.
## Methods
### `@Nonnull` `Player getPlayer();`
+ Return player that saved the location.
### `boolean isInstant();`
+ Return if scroll is instant teleport scroll or not.
### `boolean isCancelled();`
+ Check if event is cancelled.
### `void setCancelled(boolean cancelled);`
+ Cancel the event.
### `@Nullable` `String getCancelMessage();`
+ Get the message sent if event is cancelled. If null, no message will be sent.
### `void setCancelMessage(@Nullable String cancelMessage);`
+ Set the message that will be sent if event is cancelled. If null, no message will be sent.

# MysteryDustExamineEvent
### Description
Event fired when a mytery dust is examined.
### Methods
### `boolean isCancelled();`
+ Check if event is cancelled.
### `void setCancelled(boolean cancelled);`
+ Cancel the event.
### `String getCustomMessage();`
+ Get custom message for the event.
### `void setCustomMessage(String customMessage);`
+ Set custom message for the event. If not null, this message will be sent instead of the default in configuration.
### `ItemStack getFoundItem()`
+ Get the actual found item. It's a clone, can't be modified.
### `void setFoundItem(ItemStack foundItem)`
+ Set the actual found item. If null, message will be sent but no item will be added.
# OldScrollDustOffEvent
### Description
Event fired when an old scroll is dusted off.
### Methods
### `boolean isCancelled();`
+ Check if event is cancelled.
### `void setCancelled(boolean cancelled);`
+ Cancel the event.
### `String getCustomMessage();`
+ Get custom message for the event.
### `void setCustomMessage(String customMessage);`
+ Set custom message for the event. If not null, this message will be sent instead of the default in configuration.
### `OldScrollType getOldScrollType();`
+ Get the old scroll type being dusted off. Can be `OldScrollType.COMMON`, `OldScrollType.RARE,` `OldScrollType.EPIC` or `OldScrollType.LEGENDARY`.
### `ItemStack getFoundItem();`
+ Get the found item. This is clone, can't be modified.
### `void setFoundItem(ItemStack foundItem);`
+ Set the actual found item. If null, message will be sent but no item will be added.