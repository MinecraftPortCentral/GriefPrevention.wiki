Permissions

This applies to version from 207 or higher.

If you want to have a quickstart, there are 2 basic permissions you can give ```griefprevention.user``` to your players and ```griefprevention.admin``` to your staff.
Obviously these permissions are rather rough and if you want a more fine control read all permissions below and assign accordingly.

The recommended permission plugin is [LuckPerms](https://forums.spongepowered.org/t/luckperms-an-advanced-permissions-system/14274), but it also works with other like [PermissionsEX](https://forums.spongepowered.org/t/permissionsex-v2-0-api-5/6198).


# Command Overview

Arguments Key: \<required\> [optional]

## Claims

* /abandonclaim
* /abandonallclaims
* /abandontoplevelclaim
* /banitem [item]
* /unbanitem [item]
* /basicclaims
* /claimbook [player]
* /claimfarewell ["message"]
* /claimgreeting ["message"]
* /buyclaimblocks [numberOfBlocks]
* /cuboidclaims
* /inheritpermissions
* /claimlist [\<player\> [world]]
* /claiminfo [id]
* /sellclaimblocks [numberOfBlocks]
* /claimsubdivide
* /claimtransfer [player]
* /containertrust \<player\>|\<group\>
* /givepet cancel|\<player\>
* /claimname ["name"]
* /playerinfo \<player\> \<world\>|\<player\>|[\<world\>]
* /siege \<player\>

## Flags

* /claimflagdebug
* /claimflag [\<flag\> \<source\> \<target\> \<value\> [context] | \<target\> \<value\> [context]]
* /claimflaggroup \<group\> \<flag\> \<source\> \<target\> \<value\> | \<target\> \<value\>
* /claimflagplayer \<player\> \<flag\> \<source\> \<target\> \<value\> | \<target\> \<value\>
* /claimflagreset

## Admin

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


## Chat

* /ignoredplayerlist
* /ignoreplayer [player]
* /unignoreplayer [player]
* /separate \<player1\> \<player2\>
* /unseparate \<player1\> \<player2\>
* /softmute \<player\>


## Misc

* /gphelp


## Trust

* /accesstrust \<player\> \<group\>
* /permissiontrust \<player\>|\<group\>
* /trust \<player\>|\<group\>
* /untrust \<player\>|\<group\>
* /untrustall \<player\>|\<group\>
* /trustlist
