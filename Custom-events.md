The plugin adds new events that can be used by any developer in a custom plugin to modify results, items, etc..
# PlayerScrollLocationSaveEvent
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
### `@Nonnull` `Location getSavedLocation();`
+ Get the location being written in the scroll.
### `setSavedLocation(@Nonnull Location savedLocation);`
+ Set the location being written in the scroll.

# PlayerScrollUseEvent
### Description
Event fired when a scroll is used by a player.
### Methods
### `boolean isCancelled();`
+ Check if event is cancelled.
### `void setCancelled(boolean cancelled);`
+ Cancel the event.
### `@Nullable` `String getCancelMessage();`
+ Get the message sent if event is cancelled. If null, no message will be sent.
### `void setCancelMessage(@Nullable String customMessage);`
+ Set the message that will be sent if event is cancelled. If null, no message will be sent.
### `int getRemainingUses()`
+ Get the actual amount of remaining uses of this scroll. If 0 or lower scroll is about to break.
### `void setRemainingUses(int remainingUses)`
+ Set the actual amount of remaining  uses of this scroll. If 0 or lower scroll will break.
### `@Nonnull` `Location getFrom()`
+ Get the location from where the player start casting the scroll.
### `@Nonnull` `Location getTo()`
+ Get the location where the player will be teleported to when the scroll casting is completed.
### `void setTo(@Nonnull Location to)`
+ Set the location where the player will be teleported to when the scroll casting is completed.

# PlayerScrollTeleportEvent
### Description
Event fired when a player is teleported using a scroll.
### Methods
### `boolean isCancelled();`
+ Check if event is cancelled.
### `void setCancelled(boolean cancelled);`
+ Cancel the event.
### `@Nullable` `String getCancelMessage();`
+ Get the message sent if event is cancelled. If null, no message will be sent.
### `void setCancelMessage(@Nullable String customMessage);`
+ Set the message that will be sent if event is cancelled. If null, no message will be sent.
### `@Nonnull` `Location getFrom()`
+ Get the location from where the player start casting the scroll.
### `@Nonnull` `Location getTo()`
+ Get the location where the player will be teleported to when the scroll casting is completed.
### `void setTo(@Nonnull Location to)`
+ Set the location where the player will be teleported to when the scroll casting is completed.


# PlayerScrollCastEndEvent
### Description
Event fired when a player is casting a Teleport Scroll but it's interrupted.
### Methods
### `boolean isCancelled();`
+ Check if event is cancelled.
### `void setCancelled(boolean cancelled);`
+ Cancel the event.
### `@Nonnull` `CancelReason getCancelReason();`
+ Get the reason that cause the event to be fired. Can be MOVEMENT, DISCONNECT or DAMAGE.
### `@Nonnull` `Location getFrom()`
+ Get the location from where the player start casting the scroll.
### `@Nonnull` `Location getTo()`
+ Get the location where the player will be teleported to when the scroll casting is completed.
### `void setTo(@Nonnull Location to)`
+ Set the location where the player will be teleported to when the scroll casting is completed.