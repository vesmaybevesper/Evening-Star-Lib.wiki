# ClientRespawnEventCallback
_Fabric Only_

Fires on the client side when the player respawns. Equivalent to (Neo)Forge's ClientPlayerNetworkEvent.Clone

_**Example:**_

`ClientRespawnEventCallback.EVENT.register((gamemode, oldPlayer, newPlayer, connection) -> {
// your code here
});`

# LevelEvents
_Fabric Only_

## Load
Fires when a level is loaded (Client & Server)

_**Example:**_

`LevelEvents.Load.LOAD.register((LevelEvents.Load event) -> { // Your code here });`

## Unload
Fires when a level is unloaded (Client & Server)

_**Example:**_

``LevelEvents.Unload.UNLOAD.register((LevelEvents.Unload event) -> { // Your code here });``