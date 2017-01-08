This applies to version from 207 or higher.

If you want to have a quickstart, there are 2 basic permissions you can give ```griefprevention.user``` to your players and ```griefprevention.admin``` to your staff.
Obviously these permissions are rather rough and if you want a more fine control read all permissions below and assign accordingly.

The recommended permission plugin is [LuckPerms](https://forums.spongepowered.org/t/luckperms-an-advanced-permissions-system/14274), but it also works with other like [PermissionsEX](https://forums.spongepowered.org/t/permissionsex-v2-0-api-5/6198).


# Command Overview

Arguments Key: \<required\> [optional]

### Claims

* [/abandonclaim](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#abandonclaim)
* [/abandonallclaims](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#abandonallclaims)
* [/abandontoplevelclaim](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#abandontoplevelclaim)
* [/banitem [item]](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#banitem-item)
* [/unbanitem [item]](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#unbanitem-item)
* [/basicclaims](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#basicclaims)
* [/claimbook [player]](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#claimbook-player)
* [/claimfarewell \<"message"\>](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#claimfarewell-message)
* [/claimgreeting \<"message"\>](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#claimgreeting-message)
* [/buyclaimblocks [numberOfBlocks]](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#buyclaimblocks-numberofblocks)
* [/sellclaimblocks [numberOfBlocks]](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#sellclaimblocks-numberofblocks)
* [/cuboidclaims](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#cuboidclaims)
* [/inheritpermissions](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#inheritpermissions)
* [/claimlist [\<player\> [world]]](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#claimlist-player-world)
* [/claiminfo [id]](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#claiminfo-id)
* [/claimsubdivide](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#claimsubdivide)
* [/claimtransfer [player]](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#claimtransfer-player)
* [/givepet cancel|\<player\>](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#givepet-cancelplayer)
* [/claimname ["name"]](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#claimname-name)
* [/playerinfo \<player\> \<world\>|\<player\>|[\<world\>]](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#playerinfo-player-worldplayerworld)
* [/siege \<player\>](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#siege-player)

### Flags

* [/claimflagdebug](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#claimflagdebug)
* [/claimflag [\<flag\> \<source\> \<target\> \<value\> [context] | \<target\> \<value\> [context]]](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#claimflag-flag-source-target-value-context--target-value-context)
* [/claimflaggroup \<group\> \<flag\> \<source\> \<target\> \<value\> | \<target\> \<value\>](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#claimflaggroup-group-flag-source-target-value--target-value)
* [/claimflagplayer \<player\> \<flag\> \<source\> \<target\> \<value\> | \<target\> \<value\>](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#claimflagplayer-player-flag-source-target-value--target-value)
* [/claimflagreset](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#claimflagreset)

### Admin

* [/adjustbonusclaimblocks \<player\> \<amount\> [world]](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#adjustbonusclaimblocks-player-amount-world)
* [/setaccruedclaimblocks \<player\> \<amount\> [\<world\>]](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#setaccruedclaimblocks-player-amount-world)
* [/adminclaims](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#adminclaims)
* [/adminclaimlist [world]](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#adminclaimlist-world)
* [/deleteclaim](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#deleteclaim)
* [/deleteallclaims [player]](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#deleteallclaims-player)
* [/deletealladminclaims](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#deletealladminclaims)
* [/ignoreclaims](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#ignoreclaims)
* [/claimclear \<target\> [\<claim\> [\<world\>]]](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#claimclear-target-claim-world)
* [/claimpermissiongroup \<group\> [\<permission\> \<value\>]](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#claimpermissiongroup-group-permission-value)
* [/claimpermissionplayer \<player\> [\<permission\> \<value\>]](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#claimpermissionplayer-player-permission-value)
* [/restorenature](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#restorenature)
* [/restorenatureaggressive](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#restorenatureaggressive)
* [/restorenaturefill [radius]](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#restorenaturefill-radius)
* [/unlockdrops](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#unlockdrops)
* [/gpdebug \<player\> \<verbose\>|[\<verbose\>]](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#gpdebug-player-verboseverbose)
* [/gpreload](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#gpreload)


### Chat

* [/ignoredplayerlist](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#ignoredplayerlist)
* [/ignoreplayer [player]](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#ignoreplayer-player)
* [/unignoreplayer [player]](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#unignoreplayer-player)
* [/separate \<player1\> \<player2\>](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#separate-player1-player2)
* [/unseparate \<player1\> \<player2\>](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#unseparate-player1-player2)
* [/softmute \<player\>](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#softmute-player)


### Misc

* [/gphelp](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#gphelp)


### Trust

* [/accesstrust \<player\> \<group\>](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#accesstrust-player-group)
* [/permissiontrust \<player\>|\<group\>](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#permissiontrust-playergroup)
* [/containertrust \<player\>|\<group\>](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#containertrust-playergroup)
* [/trust \<player\>|\<group\>](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#trust-playergroup)
* [/untrust \<player\>|\<group\>](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#untrust-playergroup)
* [/untrustall \<player\>|\<group\>](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#untrustall-playergroup)
* [/trustlist](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#trustlist)



# Command Detail

### Claims
___
#### `/abandonclaim`
**Permission**: griefprevention.user.claim.command.abandon  

Abandons a claim

___
#### `/abandonallclaims`
**Permission**: griefprevention.user.claim.command.abandon-all  

Abandons ALL your claims

___
#### `/abandontoplevelclaim`
**Permission**: griefprevention.user.claim.command.abandon-top-level  

Abandons a claim and all its subdivisions

___
#### `/banitem [item]`
**Permission**: griefprevention.user.claim.command.ban-item  

Bans the specified item id or item in hand if no id is specified.

___
#### `/unbanitem [item]`
**Permission**: griefprevention.user.claim.command.unban-item  

Unbans the specified item id or item in hand if no id is specified.

___
#### `/basicclaims`
**Permission**: griefprevention.user.claim.command.basic-mode  
**Aliases**: `bc`

Switches the shovel tool back to basic claims mode.

___
#### `/claimbook [player]`
**Permission**: griefprevention.user.claim.command.give.book  

Gives a player a manual about claiming land.

___
#### `/claimfarewell <"message">`
**Permission**: griefprevention.user.claim.command.farewell  

Sets the farewell message of your claim

___
#### `/claimgreeting <"message">`
**Permission**: griefprevention.user.claim.command.greeting  

Sets the greeting message of your claim

___
#### `/buyclaimblocks [numberOfBlocks]`
**Permission**: griefprevention.user.claim.command.buy-blocks  
**Aliases**: `buyclaim`

Purchases additional claim blocks with server money. Doesn't work on servers without any economy plugin.

___
#### `/sellclaimblocks [numberOfBlocks]`
**Permission**: griefprevention.user.claim.command.sell-blocks  
**Aliases**: `sellclaim`

Sell your claim blocks for server money. Doesn't work on servers without any economy plugin.

___
#### `/cuboidclaims`
**Permission**: griefprevention.user.claim.command.cuboid  
**Aliases**: `cuboid`

Toggles cuboid claims mode.

___
#### `/inheritpermissions`
**Permission**: griefprevention.user.claim.command.inherit  
**Aliases**: `inherit`

Toggles subdivision inherit mode

___
#### `/claimlist [<player> [world]]`
**Permission**: griefprevention.user.claim.command.list  
**Aliases**: `claimslist`

List information about a player's claim blocks and claims.

___
#### `/claiminfo [id]`
**Permission**: griefprevention.user.claim.command.info.base  
**Aliases**: `claimsinfo`

Gets information about a claim you are standing in or by claim id.

___
#### `/claimsubdivide`
**Permission**: griefprevention.user.claim.command.subdivide-mode  
**Aliases**: `subdivideclaims`, `sc`

Switches the shovel tool to subdivision mode, used to subdivide your claims

___
#### `/claimtransfer [player]`
**Permission**: griefprevention.user.claim.command.transfer  
**Aliases**: `transferclaim`

Transfer the claim you're standing in to a player.

___
#### `/givepet cancel|<player>`
**Permission**: griefprevention.user.claim.command.give.pet  

Allows a player to give away a pet they tamed.

___
#### `/claimname ["name"]`
**Permission**: griefprevention.user.claim.command.name  

Sets the name of your claim

___
#### `/playerinfo <player> <world>|<player>|[<world>]`
**Permission**: griefprevention.user.command.info.base and griefprevention.user.command.info.others  

Gets information about a player

___
#### `/siege <player>`
**Permission**: griefprevention.user.claim.command.siege  

Initiates a siege versus another player


### Flags

___
#### `/claimflagdebug`

___
#### `/claimflag [<flag> <source> <target> <value> [context] | <target> <value> [context]]`

___
#### `/claimflaggroup <group> <flag> <source> <target> <value> | <target> <value>`

___
#### `/claimflagplayer <player> <flag> <source> <target> <value> | <target> <value>`

___
#### `/claimflagreset`


### Admin

___
#### `/adjustbonusclaimblocks <player> <amount> [world]`

___
#### `/setaccruedclaimblocks <player> <amount> [<world>]`

___
#### `/adminclaims`

___
#### `/adminclaimlist [world]`

___
#### `/deleteclaim`

___
#### `/deleteallclaims [player]`

___
#### `/deletealladminclaims`

___
#### `/ignoreclaims`

___
#### `/claimclear <target> [<claim> [<world>]]`

___
#### `/claimpermissiongroup <group> [<permission> <value>]`

___
#### `/claimpermissionplayer <player> [<permission> <value>]`

___
#### `/restorenature`

___
#### `/restorenatureaggressive`

___
#### `/restorenaturefill [radius]`

___
#### `/unlockdrops`

___
#### `/gpdebug <player> <verbose>|[<verbose>]`

___
#### `/gpreload`


### Chat

___
#### `/ignoredplayerlist`

___
#### `/ignoreplayer [player]`

___
#### `/unignoreplayer [player]`

___
#### `/separate <player1> <player2>`

___
#### `/unseparate <player1> <player2>`

___
#### `/softmute <player>`


### Misc

___
#### `/gphelp`


### Trust

___
#### `/accesstrust <player> <group>`

___
#### `/permissiontrust <player>|<group>`

___
#### `/containertrust <player>|<group>`
**Permission**: griefprevention.user.claim.command.trust.container  
___
#### `/trust <player>|<group>`

___
#### `/untrust <player>|<group>`

___
#### `/untrustall <player>|<group>`

___
#### `/trustlist`

