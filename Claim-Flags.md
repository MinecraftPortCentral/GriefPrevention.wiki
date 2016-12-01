# Claim Flags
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

**Usage:** `/cf block-break wool.1 true` or `/cf` to view list of current flag settings
