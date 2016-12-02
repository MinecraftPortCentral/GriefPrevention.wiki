######  The `claimflag` command is designed to control flags at the claim level which affects any player attempting to perform an action in your claim.
---
**Command:** `/claimflag <flag> [<source>] <target> <value> [context]`

**Arguments:**

| Argument | Description                                                                                                                                                                                                                                                                               |
|----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Flag     | The base flag to use for the permission. Example: `block-break`                                                                                                                                                                                                                                |
| Source   | Represents the root source catalog id that caused the event to occur. This argument is optional. Example: `minecraft:player`                                                                                                                                                                                          |
| Target   | Represents the catalog ID of the block, entity, or item. Example: `minecraft:creeper` for the entity ID of a creeper. If using a block ID, you can use meta value such as `wool.1` which would affect orange wool. If you want any target then specify the word `any` as the target. |
| Value    | The tristate value. Supports true, false, undefined, default, 0, -1.                                                                                                                                                                                                                      |
| Context  | Optional argument that accepts `default` which is used for changing the default flag value on the type of claim you are in, or `override` which all claims(except wilderness) will check first.                                                                                           |

**Alias:** `/cf`

**Permission:** `griefprevention.claim.command.flags.base`

**Usage:** `/claimflag <flag> [<source>] <target> <value> [context]` or `/cf` to view list of current flag settings

***

**Examples:**

These examples will show specific usage with claim flags to give you better ideas on what they can be used for.

| Example                                                                   | Command                                                                  |
|---------------------------------------------------------------------------|--------------------------------------------------------------------------|
| Allow all players to right click on signs inside of claim. (Shop plugin?) | `/cf interact-block-secondary minecraft:player minecraft:wall_sign true` |
| Allow players to break Orange wool inside of a claim.                     | `/cf block-break minecraft:player minecraft:wool.1 true`                 |
| Allow ComputerCraft Turtles to place blocks inside of a claim.            | `/cf block-place TurtlePlayer any true`                                  |
| Allow ComputerCraft Turtles to break wheat inside of a claim.             | `/cf block-break TurtlePlayer minecraft:wheat true`                      |
| Allow Pixelmon projectiles to collide with any block in the world.  (Override) | `/cf projectile-impact-block pixelmon any true override`            |
| Allow Pixelmon to spawn in any claims in the world. (Override)            | `/cf entity-spawn pixelmon true override`                                |