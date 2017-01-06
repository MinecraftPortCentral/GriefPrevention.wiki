# Flags
Flags allow for very specific control of actions by Players or Groups both inside and outside of claims.
Default Flags can be overridden or per claim specific Flags can be used.
Using **/cf** Provides you a UI to edit any flags

## Available Flags
All Info provided inside () will be one of the examples.

**_The most current list will always be available [here](https://github.com/MinecraftPortCentral/GriefPrevention/blob/master/src/me/ryanhamshire/griefprevention/GPFlags.java)._**
- **block-break** - Use to manage block breaking (Allowing to break a Dirt Block)
- **block-place** - Use to manage block placing (Allowing to place a Dirt Block)
- **command-execute** - Use to manage execution of commands (Doing /msg inside claim)
- **command-execute-pvp** - Use to manage execution of commands during PvP combat (Being able to /tp when in PvP)
- **enter-claim** - Use to manage entering claims (Not Allowing a Random Player to walk into the Claim)
- **collide-block** - Use to manage collisions with blocks (Colliding with Bricks)
- **collide-entity** - Use to manage collisions with entities (Colliding with a Pixelmon)
- **entity-damage** - Use to manage damage taken by entities (A Zombie hurting Random Player)
- **entity-damage** - Use to manage fall damage taken by entities (A player falling 10 blocks and hitting the ground)
- **entity-riding** - Use to manage riding of entities (Riding Horses,Pixelmon,Boats,etc)
- **entity-spawn** - Use to manage entity spawning (Being able to use spawn eggs or Chicken eggs)
- **entity-teleport-from** - Use to manage entity teleporting from claim (An Enderman teleporting from inside the claim)
- **entity-teleport-to** - Use to manage entity teleporting inside claim (An Enderman teleporting to inside the claim)
- **exit-claim** - Use to manage exiting claims (Not allowing Random Player to walk out of claim)
- **explosion** - Use to manage explosions (TNT Exploding anywhere)
- **explosion-surface** - Use to manage on or above the surface (TNT on Surface or Air)
- **fire-spread** - Use to manage fire spreading (Fire spreading through wood)
- **interact-block-primary** - Use to manage left-click interaction with blocks (Hitting a Dragon Egg)
- **interact-block-secondary** - Use to manage right-click interaction with blocks (Opening a Pixelmon PC)
- **interact-entity-primary** - Use to manage left-click interaction with entities (Hitting a Chicken to deal damage)
- **interact-entity-secondary** - Use to manage right-click interaction with entities (Feeding seeds to Chicken)
- **interact-inventory** - Use to manage interaction with inventories (Being able to open Chest)
- **interact-item-primary** - Use to manage left-click interaction with items ()
- **interact-item-secondary** - Use to manage right-click interaction with items ()
- **item-drop** - Use to manage Players dropping items (Random Player not being able to drop a dirt block)
- **item-pickup** - Use to manage picking up dropped items (Random Player not being to pick up a dropped dirt block)
- **item-spawn** - Use to manage spawning of items from blocks or items in the world (Like Pixelmon Gift Box)
- **item-use** - Use to manage use of items (Random player using potions|Ender pearls|Exp all)
- **liquid-flow** - Use to manage liquid flow (Control the flow of water or lava flow)
- **portal-use** - Use to manage use portals (Control the use of Nether portals)
- **projectile-impact-block** - Use to manage a projectile hitting a block (When an arrow hits a dirt block)
- **projectile-impact-entity** - Use to manage a projectile hitting a entity (When an arrow hits a Pixelmon|Mobs)

## Usage

Flags can be applied to Players, Groups with or without a specific claim context. The can also be applied to all Basic|Wilderness|Admin Claims directly.

### Commands

| Target | Command |
| ------ | ------- |
| Player (Global) | Add the following permission to the player:<br />`griefprevention.flag.<flag>` |
| Player (Claim) | `/cfp  <flag> [source] <target> <value>` |
| Group (Global) | Add the following permission to the group:<br />`griefprevention.flag.<flag>` |
| Group (Claim) | `/cfg <flag> [source] <target> <value>` |
| Claim | `/cf <flag> [source] <target> <value>` |

### Command Arguments

`<mandatory> [optional]`

| Arguments | Description |
| --------- | ----------- |
| `<flag>` | The action or event to manage [`flag`](#available-flags) |
| `[source]` | What triggers the flag ie. `minecraft:player`, these can be skipped if no source will be used |
| `<target>` | What is to be affected by the action ie. `minecraft:dirt` |
| `<value>` | Whether to allow, deny or remove the flag `false|undefined|true`, instead of `undefined` you can use `0` |