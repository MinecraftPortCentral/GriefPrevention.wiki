:warning: In this page, we will explain how to start using GriefPrevention in your Sponge server step by step. Be sure that you are running GriefPrevention in a **Sponge** Server, not a **Bukkit** Server. :warning: 

## Getting Started

### Requirements

* A permissions plugin (We recommend [LuckPerms](https://forums.spongepowered.org/t/luckperms-an-advanced-permissions-system/14274), but other will also work)
* An up-to-date sponge [version](https://www.spongepowered.org/downloads)

### Installation

Grab the latest GriefPrevention jar from our [official download page](files.minecraftforge.net/maven/me/ryanhamshire/griefprevention/). Be sure to choose your correct Minecraft version, and keep it always updated! After the download drop it into your severs mods folder.

Now start your server once to generate all configuration files, to check if GriefPrevention was loaded sucessfully you can type `/sponge plugins`. Next shut down your server and start configuring your server.

### Configuration

All configuration files can be found in a folder called `griefprevention` in your servers config directory.

```
config/
└── griefprevention/
    ├── Logs
    ├── worlds
    │   ├── minecraft
    │   │   ├── overworld
    │   │   ├── nether
    │   │   └── other...
    │   └── global.conf
    ├── _schemaVersion
    ├── bannedWords.txt
    ├── messages.conf
    └── softMute.txt
```

You can change a number of settings in the config file. The file has detailed annotations that should make it clear what each option does. There are three types of configs:

* Global
* Dimension
* World

Global configuration files can affect all of a server’s worlds and dimensions. This is the default level for configs. Dimension configuration files are used to affect a certain dimension or group of worlds. These types of configs will override the global config files. World configuration files are used to modify individual worlds only. World configs override dimension and global configs. To enable the dimension or world configs you have to set ´config-enabled=true´ inside the config you want to be active.

### Permissions

After install GriefPrevention correctly, you need to give your players permission to claim land, they aren't given by default. The only permission needed for basic GP setup is `griefprevention.user`. For basic admin setup, use the permission `griefprevention.admin`. 

If you want more fine tuned permissions you can find all permissions [here](https://github.com/MinecraftPortCentral/GriefPrevention/blob/bleeding/src/me/ryanhamshire/griefprevention/permission/GPPermissions.java) and for a list of all command permissions & their usage check [here](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Commands-Usage-&-Permissions). 

To apply the above permissions in LuckPerms, run the following command

```
/lp group <defaultgroup> permission set griefprevention.user
```

For ´defaultgroup´ use your default group, use "default" if you don't have one.
