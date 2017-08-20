# IMPORTANT - Before upgrading to 4.0.0+ READ

This is a MAJOR update and it is highly suggested to make a full backup
of all your data before upgrading. You've been warned!

This new update alters how change blocks are counted in order to balance
the 3D claiming system. The following has changed :
*  Each block now costs 1 claim block.
*  Y is now factored into claim block cost.
*  2D claims must be between bedrock to sky.
*  Any claim between bedrock and sky is 3D.
*  A 2D chunk (16x16x256) claim costs 65,536 blocks instead of 256 since Y is always counted.

In order to migrate your existing claimblock playerdata, edit GP's global config
and under the playerdata category, set 'migration-town-block-rate' to a
value you want each claim block total to be multiplied with. The
recommended default is 256, however you may set it to whatever you
please. Setting the value to 0 will reset all claimblock accrual data.
The migrator will only run once as it flags each data file it changes.

If you need to run the migrator again, restore your playerdata to what it was BEFORE migration. Attempting to run the migrator a second time without doing this will do nothing as each playerdata file is flagged that it has been migrated.


# GriefPrevention Wiki
*For SpongePowered servers. Based on, but different from the Bukkit version of the same name.*

* [Sponge Forums](https://forums.spongepowered.org/t/griefprevention-official-thread-1-8-9-1-10-2-1-11/1123)  
* [Official Downloads](https://files.minecraftforge.net/maven/me/ryanhamshire/griefprevention/)  
* [Discord Server](https://discord.gg/jy4FQDz) - for support, questions, or general GriefPrevention related talk.

A definitive all-in-one solution for protecting your servers and worlds against griefers, trolls, bullies or malicious players.
It works out of the box and fully integrates with your permission plugin, although we strongly recommend the latest version of [LuckPerms](https://ci.lucko.me/job/LuckPerms/) due to some bugs with other plugins. 

It has an intuitive user interface for modifying flags and for administering claims, which is easy to read and easy to modify.

It will work on both Vanilla and Forge servers (Latest SpongeVanilla/SpongeForge (b1878+))

Note: PermissionEx is NOT supported as it is a dead plugin.