### In this page, we will explain how to start using GriefPrevention in your Sponge server step by step. Be sure that you are running GriefPrevention in a **Sponge** Server, not a **Bukkit** Server.

## Getting Started:

1. First, you need a ready Permissions plugin. We recommend [LuckPerms](´https://forums.spongepowered.org/t/luckperms-an-advanced-permissions-system/14274), but GriefPrevention also works with [PermissionsEX](https://ci.yawk.at/view/PermissionsEx/job/PermissionsEx/142/artifact/PermissionsEx-Sponge.jar) or [PermissionManager](https://forums.spongepowered.org/t/key-permissionmanager-v2-5-1-api-6-x-5-x-4-2-0-gb-fr-ru-and-more/12310). Drop **one** of those in your mods folder and set it up.

2. Now, you need the GriefPrevention jar. You can download it from the official downloads page, [here](files.minecraftforge.net/maven/me/ryanhamshire/griefprevention/). Be sure to choose your minecraft version, and keep it always updated! Download and drop it into your mods folder.

3. Start your server. Now, you should be able to see GriefPrevention loaded by typing **/sponge plugins**. The default claiming tool is an Golden Shovel, your players will only be able to claim land using one. If you want to change it, go to **/config/griefprevention/world/global.conf** and change the default claiming tool.

## Hey, my players don't have permission to claim land! How do I fix?

After install GriefPrevention correctly, you need to give your players permission to claim land, they aren't given by default. The 2 needed permissions to claim land are `griefprevention.claim.command` and `griefprevention.claim.create`. In LuckPerms, you can easily do it by running the command 

    **/lp group <your default group one, use **`default` **if you dont have one> permission set griefprevention.claim.command** and

    **/lp group <your default group one, use **`default` **if you dont have one> permission set griefprevention.claim.create**.

