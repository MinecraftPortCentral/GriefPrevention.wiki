This applies to version from 207 or higher.

If you want to have a quickstart, there are 2 basic permissions you can give ```griefprevention.user``` to your players and ```griefprevention.admin``` to your staff.
Obviously these permissions are rather rough and if you want a more fine control read all permissions below and assign accordingly.

The recommended permission plugin is [LuckPerms](https://forums.spongepowered.org/t/luckperms-an-advanced-permissions-system/14274), but it also works with other like [PermissionsEX](https://forums.spongepowered.org/t/permissionsex-v2-0-api-5/6198).


# Command Overview

Arguments Key: \<required\> [optional]

### Claims

* /abandonclaim
* /abandonallclaims
* /abandontoplevelclaim
* /banitem [item]
* /unbanitem [item]
* /basicclaims
* /claimbook [player]
* /claimfarewell \<"message"\>
* /claimgreeting \<"message"\>
* /buyclaimblocks [numberOfBlocks]
* /sellclaimblocks [numberOfBlocks]
* /cuboidclaims
* /inheritpermissions
* /claimlist [\<player\> [world]]
* /claiminfo [id]
* /claimsubdivide
* /claimtransfer [player]
* /givepet cancel|\<player\>
* /claimname ["name"]
* /playerinfo \<player\> \<world\>|\<player\>|[\<world\>]
* /siege \<player\>

### Flags

* /claimflagdebug
* /claimflag [\<flag\> \<source\> \<target\> \<value\> [context] | \<target\> \<value\> [context]]
* /claimflaggroup \<group\> \<flag\> \<source\> \<target\> \<value\> | \<target\> \<value\>
* /claimflagplayer \<player\> \<flag\> \<source\> \<target\> \<value\> | \<target\> \<value\>
* /claimflagreset

### Admin

* /adjustbonusclaimblocks \<player\> \<amount\> [world]
* /setaccruedclaimblocks \<player\> \<amount\> [\<world\>]
* /adminclaims
* /adminclaimlist [world]
* /deleteclaim
* /deleteallclaims [player]
* /deletealladminclaims
* /ignoreclaims
* /claimclear \<target\> [\<claim\> [\<world\>]]
* /claimpermissiongroup \<group\> [\<permission\> \<value\>]
* /claimpermissionplayer \<player\> [\<permission\> \<value\>]
* /restorenature
* /restorenatureaggressive
* /restorenaturefill [radius]
* /unlockdrops
* /gpdebug \<player\> \<verbose\>|[\<verbose\>]
* /gpreload


### Chat

* /ignoredplayerlist
* /ignoreplayer [player]
* /unignoreplayer [player]
* /separate \<player1\> \<player2\>
* /unseparate \<player1\> \<player2\>
* /softmute \<player\>


### Misc

* /gphelp


### Trust

* /accesstrust \<player\> \<group\>
* /permissiontrust \<player\>|\<group\>
* /containertrust \<player\>|\<group\>
* /trust \<player\>|\<group\>
* /untrust \<player\>|\<group\>
* /untrustall \<player\>|\<group\>
* /trustlist


# Command Detail

### Claims
___
#### `abandonclaim`
**Permission**: griefprevention.user.claim.command.abandon  

Abandons a claim

___
#### `abandonallclaims`
**Permission**: griefprevention.user.claim.command.abandon-all  

Abandons ALL your claims

___
#### `abandontoplevelclaim`
**Permission**: griefprevention.user.claim.command.abandon-top-level  

Abandons a claim and all its subdivisions

___
#### `banitem [item]`
**Permission**: griefprevention.user.claim.command.ban-item  

Bans the specified item id or item in hand if no id is specified.

___
#### `unbanitem [item]`
**Permission**: griefprevention.user.claim.command.unban-item  

Unbans the specified item id or item in hand if no id is specified.

___
#### `basicclaims`
**Permission**: griefprevention.user.claim.command.basic-mode  
**Aliases**: `bc`

Switches the shovel tool back to basic claims mode.

___
#### `claimbook [player]`
**Permission**: griefprevention.user.claim.command.give.book  

Gives a player a manual about claiming land.

___
#### `claimfarewell \<"message"\>`
**Permission**: griefprevention.user.claim.command.farewell  

Sets the farewell message of your claim

___
#### `claimgreeting \<"message"\>`
**Permission**: griefprevention.user.claim.command.greeting  

Sets the greeting message of your claim

___
#### `buyclaimblocks [numberOfBlocks]`
**Permission**: griefprevention.user.claim.command.buy-blocks  
**Aliases**: `buyclaim`

Purchases additional claim blocks with server money. Doesn't work on servers without any economy plugin.

___
#### `sellclaimblocks [numberOfBlocks]`
**Permission**: griefprevention.user.claim.command.sell-blocks  
**Aliases**: `sellclaim`

Sell your claim blocks for server money. Doesn't work on servers without any economy plugin.

___
#### `cuboidclaims`
**Permission**: griefprevention.user.claim.command.cuboid  
**Aliases**: `cuboid`

Toggles cuboid claims mode.

___
#### `inheritpermissions`
**Permission**: griefprevention.user.claim.command.inherit  
**Aliases**: `inherit`

Toggles subdivision inherit mode

___
#### `claimlist [\<player\> [world]]`
**Permission**: griefprevention.user.claim.command.list  
**Aliases**: `claimslist`

List information about a player's claim blocks and claims.

___
#### `claiminfo [id]`
**Permission**: griefprevention.user.claim.command.info.base  
**Aliases**: `claimsinfo`

Gets information about a claim you are standing in or by claim id.

___
#### `claimsubdivide`
**Permission**: griefprevention.user.claim.command.subdivide-mode  
**Aliases**: `subdivideclaims`, `sc`

Switches the shovel tool to subdivision mode, used to subdivide your claims

___
#### `claimtransfer [player]`
**Permission**: griefprevention.user.claim.command.transfer  
**Aliases**: `transferclaim`

Transfer the claim you're standing in to a player.

___
#### `givepet cancel|\<player\>`
**Permission**: griefprevention.user.claim.command.give.pet  

Allows a player to give away a pet they tamed.

___
#### `claimname ["name"]`
**Permission**: griefprevention.user.claim.command.name  

Sets the name of your claim

___
#### `playerinfo \<player\> \<world\>|\<player\>|[\<world\>]`
**Permission**: griefprevention.user.command.info.base and griefprevention.user.command.info.others  

Gets information about a player

___
#### `siege \<player\>`
**Permission**: griefprevention.user.claim.command.siege  

Initiates a siege versus another player


### Flags

___
#### `claimflagdebug`

___
#### `claimflag [\<flag\> \<source\> \<target\> \<value\> [context] | \<target\> \<value\> [context]]`

___
#### `claimflaggroup \<group\> \<flag\> \<source\> \<target\> \<value\> | \<target\> \<value\>`

___
#### `claimflagplayer \<player\> \<flag\> \<source\> \<target\> \<value\> | \<target\> \<value\>`

___
#### `claimflagreset`


### Admin

___
#### `adjustbonusclaimblocks \<player\> \<amount\> [world]`

___
#### `setaccruedclaimblocks \<player\> \<amount\> [\<world\>]`

___
#### `adminclaims`

___
#### `adminclaimlist [world]`

___
#### `deleteclaim`

___
#### `deleteallclaims [player]`

___
#### `deletealladminclaims`

___
#### `ignoreclaims`

___
#### `claimclear \<target\> [\<claim\> [\<world\>]]`

___
#### `claimpermissiongroup \<group\> [\<permission\> \<value\>]`

___
#### `claimpermissionplayer \<player\> [\<permission\> \<value\>]`

___
#### `restorenature`

___
#### `restorenatureaggressive`

___
#### `restorenaturefill [radius]`

___
#### `unlockdrops`

___
#### `gpdebug \<player\> \<verbose\>|[\<verbose\>]`

___
#### `gpreload`


### Chat

___
#### `ignoredplayerlist`

___
#### `ignoreplayer [player]`

___
#### `unignoreplayer [player]`

___
#### `separate \<player1\> \<player2\>`

___
#### `unseparate \<player1\> \<player2\>`

___
#### `softmute \<player\>`


### Misc

___
#### `gphelp`


### Trust

___
#### `accesstrust \<player\> \<group\>

___
#### `permissiontrust \<player\>|\<group\>

___
#### `containertrust \<player\>|\<group\>
**Permission**: griefprevention.user.claim.command.trust.container  
___
#### `trust \<player\>|\<group\>

___
#### `untrust \<player\>|\<group\>

___
#### `untrustall \<player\>|\<group\>

___
#### `trustlist

