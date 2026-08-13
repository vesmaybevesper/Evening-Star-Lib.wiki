`ESLModChecks.isIris()`: Returns a boolean representing if Iris is present on the client or not.

`ESLModChecks.isShaders()`: Returns a boolean representing if a shaderpack is currently in use (Runs `isIris()` within itself, no need to double up). Requires compiling against Iris at minimum.

`ESLModChecks.isSodiumLike()`: Returns a boolean representing if Sodium, Embeddium, or Rubidium is present on the client or not.

`ESLModChecks.sodiumLikeTyoe()`: Returns a String of the name of which Sodium-like mod is present. Runs `isSodiumLike()` within itself.

_**Deprecated**_

`ESLModChecks.isSodium()`: Returns a boolean representing if Sodium is present on the client or not.