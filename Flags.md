# Claimflag 
### This command is designed to control flags at the claim level which affects any player attempting to perform an action in your claim.

**Command:** `/claimflag <flag> <target> <value> [subject|context]`

**Arguments:**

**Flag:** The base flag to use for the permission. Ex. 'block-break'

**Target:**' Represents the catalog id of the block, entity, or item. So for example, minecraft:creeper for the entity id of a creeper. If using a block id, you can use blockstate's which you surround with square brackets '[ ]'. Within the brackets, you enter a property followed by value so an example would be wool[color=lime]. If you want any target then specify the word 'any' as the target.

**Value:** The tristate value. Supports true, false, undefined, default, 0, -1.

**Context:** Optional argument that accepts a source id (entity, block, or item), 'default' which is used for changing the default flag value on the type of claim you are in, or 'override' which all claims(except wilderness) will check first.

**Alias:** /cf

**Permission:** griefprevention.claim.command.flags.base

**Usage:** /cf block-break wool[color=orange] true or /cf to view list of current flag settings