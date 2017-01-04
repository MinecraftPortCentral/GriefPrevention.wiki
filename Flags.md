# Flags
Flags allow for very specific control of actions by Players or Groups both inside and outside of claims.

## Available Flags

**_The most current list will always be available [here](https://github.com/MinecraftPortCentral/GriefPrevention/blob/master/src/me/ryanhamshire/griefprevention/GPFlags.java)._**
- **block-break** - Use to manage block breaking
- **block-place** - Use to manage block placing
- **command-execute** - Use to manage execution of commands
- **command-execute-pvp** - Use to manage execution of commands during PvP combat
- **enter-claim** - Use to manage entering claims
- **collide-block** - Use to manage collisions with blocks
- **collide-entity** - Use to manage collisions with entities
- **entity-damage** - Use to manage damage taken by entities
- **entity-riding** - Use to manage riding of entities
- **entity-spawn** - Use to manage entity spawning
- **entity-teleport-from** -
- **entity-teleport-to** -
- **exit-claim** - Use to manage exiting claims
- **explosion** - Use to manage explosions
- **explosion-surface** - Use to manage on or above the surface
- **fire-spread** - Use to manage fire spreading
- **interact-block-primary** - Use to manage left-click interaction with blocks
- **interact-block-secondary** - Use to manage right-click interaction with blocks
- **interact-entity-primary** - Use to manage left-click interaction with entities
- **interact-entity-secondary** - Use to manage right-click interaction with entities
- **interact-inventory** - Use to manage interaction with inventories
- **interact-item-primary** - Use to manage left-click interaction with items
- **interact-item-secondary** - Use to manage right-click interaction with items
- **item-drop** - Use to manage Players dropping items
- **item-pickup** - Use to manage picking up dropped items
- **item-spawn** - Use to manage spawning of items from blocks or items in the world
- **item-use** - Use to manage use of items
- **liquid-flow** - Use to manage liquid flow
- **portal-use** - Use to manage use portals
- **projectile-impact-block** -
- **projectile-impact-entity** -
- **pvp** - Used to manage PvP

## Usage

Flags can be applied to Players, Groups with or without a specific claim context. The can also be applied to claims directly.

### Commands

| Target | Command |
| ------ | ------- |
| Player (Global) | Add the following permission to the player:<br />`griefprevention.claim.flag.<flag>` |
| Player (Claim) | `/cfp  <flag> [source] <target> <value>` |
| Group (Global) | Add the following permission to the group:<br />`griefprevention.claim.flag.<flag>` |
| Group (Claim) | `/cfg <flag> [source] <target> <value>` |
| Claim | `/cf <flag> [source] <target> <value>` |

### Command Arguments

`<mandatory> [optional]`

| Arguments | Description |
| --------- | ----------- |
| `<flag>` | The action or event to manage [`flag`](#available-flags) |
| `[source]` | What triggers the flag ie. `minecraft:player, these can be skipped if no source will be used |
| `<target>` | What is to be affected by the action ie. `minecraft:dirt` |
| `<value>` | Whether to allow, deny or remove the flag `false|undefined|true`, instead of `undefined` you can `0` |