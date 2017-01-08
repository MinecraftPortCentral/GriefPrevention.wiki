⚠️ This wiki page is for version 2.3.0.207 or newer, for 1.8.9 permissions check [this page](https://github.com/MinecraftPortCentral/GriefPrevention/blob/1.8.9/src/me/ryanhamshire/griefprevention/GPPermissions.java#L25). ⚠️ 

This page only covers permissions for commands, to see all current permission go [here](https://github.com/MinecraftPortCentral/GriefPrevention/blob/bleeding/src/me/ryanhamshire/griefprevention/permission/GPPermissions.java).

If you want to have a quickstart, there are 2 basic permissions you can give ```griefprevention.user``` to your players and ```griefprevention.admin``` to your staff.
Obviously these permissions are rather rough and if you want a more fine control read all permissions below and assign accordingly.

The recommended permission plugin is [LuckPerms](https://forums.spongepowered.org/t/luckperms-an-advanced-permissions-system/14274), but it will also work with other ones like [PermissionsEX](https://forums.spongepowered.org/t/permissionsex-v2-0-api-5/6198).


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

### Trust

* [/accesstrust \<player\> \<group\>](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#accesstrust-player-group)
* [/permissiontrust \<player\>|\<group\>](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#permissiontrust-playergroup)
* [/containertrust \<player\>|\<group\>](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#containertrust-playergroup)
* [/trust \<player\>|\<group\>](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#trust-playergroup)
* [/untrust \<player\>|\<group\>](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#untrust-playergroup)
* [/untrustall \<player\>|\<group\>](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#untrustall-playergroup)
* [/trustlist](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions#trustlist)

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
**Permission**: griefprevention.user.claim.command.flag.debug  
**Aliases**: `cfd`

Toggles claim flag debug mode

___
#### `/claimflag [<flag> <source> <target> <value> [context] | <target> <value> [context]]`
**Permission**: griefprevention.user.claim.command.flag.base  
**Aliases**: `cf`

Gets/Sets claim flags in the claim you are standing in.

___
#### `/claimflaggroup <group> <flag> <source> <target> <value> | <target> <value>`
**Permission**: griefprevention.user.claim.command.flag.group  
**Aliases**: `cfg`

Gets/Sets flag permission for a group in claim you are standing in.

___
#### `/claimflagplayer <player> <flag> <source> <target> <value> | <target> <value>`
**Permission**: griefprevention.user.claim.command.flag.player  
**Aliases**: `cfp`

Adds flag permission to player.

___
#### `/claimflagreset`
**Permission**: griefprevention.user.claim.command.flag.reset  
**Aliases**: `cfr`

Resets a claim to flag defaults.


### Trust

___
#### `/accesstrust <player> <group>`
**Permission**: griefprevention.user.claim.command.trust.access  
**Aliases**: `at`

Grants a player entry to your claim(s) and use of your bed

___
#### `/permissiontrust <player>|<group>`
**Permission**: griefprevention.user.claim.command.trust.permission
**Aliases**: `pt`

Grants a player permission to grant their level of permission to others

___
#### `/containertrust <player>|<group>`
**Permission**: griefprevention.user.claim.command.trust.container  
**Aliases**: `ct`

Grants a player access to your claim's containers, crops, animals, bed, buttons, and levers

___
#### `/trust <player>|<group>`
**Permission**: griefprevention.user.claim.command.trust.build  
**Aliases**: `t`

Grants a player edit access to your claim(s)

___
#### `/untrust <player>|<group>`
**Permission**: griefprevention.user.claim.command.trust.remove  
**Aliases**: `ut`

Revokes a player's access to your claim

___
#### `/untrustall <player>|<group>`
**Permission**: griefprevention.user.claim.command.trust.remove  
**Aliases**: `uta`

Revokes a player's access to all your claims

___
#### `/trustlist`
**Permission**: griefprevention.user.claim.command.trust.list  

Lists permissions for the claim you're standing in


### Admin

___
#### `/adjustbonusclaimblocks <player> <amount> [world]`
**Permission**: griefprevention.admin.claim.command.adjust-claim-blocks  
**Aliases**: `acb`

Adds or subtracts bonus claim blocks for a player

___
#### `/setaccruedclaimblocks <player> <amount> [<world>]`
**Permission**: griefprevention.admin.command.set-accrued-claim-blocks  
**Aliases**: `scb`

Updates a player's accrued claim block total.

___
#### `/adminclaims`
**Permission**: griefprevention.admin.claim.command.admin-mode  
**Aliases**: `ac`

Switches the shovel tool to administrative claims mode

___
#### `/adminclaimlist [world]`
**Permission**: griefprevention.admin.claim.command.list.admin  
**Aliases**: `adminclaimslist`, `claimadminlist`

List all administrative claims

___
#### `/deleteclaim`
**Permission**: griefprevention.admin.claim.command.delete.base  
**Aliases**: `dc`

Deletes the claim you're standing in, even if it's not your claim

___
#### `/deleteallclaims [player]`
**Permission**: griefprevention.admin.claim.command.delete-claims  
**Aliases**: `dac`

Delete all of another player's claims

___
#### `/deletealladminclaims`
**Permission**: griefprevention.admin.command.delete-admin-claims  

Deletes all administrative claims

___
#### `/ignoreclaims`
**Permission**: griefprevention.admin.claim.command.ignore.base  
**Aliases**: `ic`

Toggles ignore claims mode

___
#### `/claimclear <target> [<claim> [<world>]]`
**Permission**: griefprevention.admin.claim.command.clear  

Allows clearing of entities within one or more claims.

___
#### `/claimpermissiongroup <group> [<permission> <value>]`
**Permission**: griefprevention.admin.claim.command.permission-group  
**Aliases**: `cpg`

Sets a permission on a group with a claim context

___
#### `/claimpermissionplayer <player> [<permission> <value>]`
**Permission**: griefprevention.admin.claim.command.permission-player  
**Aliases**: `cpp`

Sets a permission on a player with a claim context

___
#### `/restorenature`
**Permission**: griefprevention.admin.command.restore-nature.base  
**Aliases**: `rn`

Switches the shovel tool to restoration mode

___
#### `/restorenatureaggressive`
**Permission**: griefprevention.admin.command.restore-nature.aggressive  
**Aliases**: `rna`

Switches the shovel tool to aggressive restoration mode

___
#### `/restorenaturefill [radius]`
**Permission**: griefprevention.admin.command.restore-nature.fill  
**Aliases**: `rnf`

Switches the shovel tool to fill mode

___
#### `/unlockdrops`
**Permission**: griefprevention.admin.command.unlock-drops

Allows other players to pick up the items you dropped when you died

___
#### `/gpdebug <player> <verbose>|[<verbose>]`
**Permission**: griefprevention.admin.claim.command.debug

Toggles debug

___
#### `/gpreload`
**Permission**: griefprevention.admin.command.reload

Reloads Grief Prevention's configuration settings


### Chat

___
#### `/ignoredplayerlist`
**Permission**: griefprevention.admin.chat.command.list  
**Aliases**: `ignoredlist`

Lists the players you're ignoring in chat

___
#### `/ignoreplayer [player]`
**Permission**: griefprevention.user.chat.command.ignore  
**Aliases**: `ignore`

Ignores another player's chat messages

___
#### `/unignoreplayer [player]`
**Permission**: griefprevention.user.chat.command.unignore  
**Aliases**: `unignore`

Unignores another player's chat messages

___
#### `/separate <player1> <player2>`
**Permission**: griefprevention.admin.chat.command.separate  

Forces two players to ignore each other in chat

___
#### `/unseparate <player1> <player2>`
**Permission**: griefprevention.admin.chat.command.unseparate  

Reverses /separate

___
#### `/softmute <player>`
**Permission**: griefprevention.admin.chat.command.softmute  

Toggles whether a player's messages will only reach other soft-muted players


### Misc

___
#### `/gphelp`
**Permission**: griefprevention.user.command.help  

Lists detailed information on each command.

