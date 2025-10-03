# ClientRespawnEventCallback
_Fabric Only_

Fires on the client side when the player respawns. Equivalent to (Neo)Forge's ClientPlayerNetworkEvent.Clone

_**Example:**_

`ClientRespawnEventCallback.EVENT.register((gamemode, oldPlayer, newPlayer, connection) -> {
// your code here
});`