⚠️ This wiki page is for version 2.3.0.207 or newer, for 1.8.9 permissions check [this page](https://github.com/MinecraftPortCentral/GriefPrevention/blob/1.8.9/src/me/ryanhamshire/griefprevention/GPPermissions.java#L25). ⚠️ 

If you want to have a quickstart, there are 2 basic permissions you can give ```griefprevention.user``` to your players and ```griefprevention.admin``` to your staff.
Obviously these permissions are rather rough and if you want a more fine control read all permissions below and assign accordingly.

The recommended permission plugin is [LuckPerms](https://forums.spongepowered.org/t/luckperms-an-advanced-permissions-system/14274), but it will also work with other ones like [PermissionsEX](https://forums.spongepowered.org/t/permissionsex-v2-0-api-5/6198).

# Claims
| Permission Node | Description |
| --------- | ----------- |
| griefprevention.user.claim.command.abandon | Allows to abandon claims |
| griefprevention.user.claim.command.abandon-all | Allows to abandon all claims |
| griefprevention.user.claim.command.abandon-top-level | Allows to abandon a claim and all its subdivisions |
| griefprevention.user.claim.command.cuboid | Allows to toggle cuboid claims mode |
| griefprevention.user.claim.command.list | Allows to list player claims |
| griefprevention.user.claim.command.basic-mode | Allows to use basic claim shovel mode |
| griefprevention.user.claim.command.give.book | Allows players to get a manual about claiming |
| griefprevention.user.claim.command.give.pet | Allows a player to give away a pet they tamed |
| griefprevention.user.claim.command.info.others | Allows to get information about others claims |
| griefprevention.user.claim.command.info.base | Allows to get information about claims |
| griefprevention.user.claim.command.info.teleport.others | Allows a user to use the teleport feature in claiminfo on other claims |
| griefprevention.user.claim.command.info.teleport.base | Allows a user to use the teleport feature in claiminfo |
| griefprevention.user.claim.command.name | Allows to set a claimname |
| griefprevention.user.claim.command.farewell | Allows to set a claim farewell |
| griefprevention.user.claim.command.greeting | Allows to set a claim greeting |
| griefprevention.user.claim.command.subdivide-mode | Allows to use subdivide shovel mode |
| griefprevention.user.claim.command.transfer | Allows to transfer own claims |
| griefprevention.user.claim.command.buy-blocks | Allows to buy claimblocks (needs economy plugin) |
| griefprevention.user.claim.command.sell-blocks | Allows to sell claimblocks (needs economy plugin) |
| griefprevention.user.claim.command.list-flags | Allows to list claim flags |
| griefprevention.user.claim.command.ban-item | Allows to ban items in claims |
| griefprevention.user.claim.command.unban-item | Allows to unban items in claims |
| griefprevention.user.claim.command.siege | Allows to use siege command |
| griefprevention.user.claim.command.inherit | Allows to toggle inheritance from parent claim |
| griefprevention.user.claim.create | Allows to create a basic claim |
| griefprevention.user.claim.cuboid.basic | Allows to create/resize basic claims in 3D mode |
| griefprevention.user.claim.cuboid.subdivision | Allows to create/resize subdivisions in 3D mode |
| griefprevention.user.claim.resize | Allows to resize claims |
| griefprevention.user.claim.siege.immune | Can't be target of a siege |
| griefprevention.user.claim.visualize | Allows player to visualize their claims |
| griefprevention.user.claim.visualize.nearby | Allows player to visualize nearby claims |
| griefprevention.user.command.info.base | Allows to get information about self |
| griefprevention.user.command.info.others | Allows to get information about another player |

# Flags
| Permission Node | Description |
| --------- | ----------- |
| griefprevention.user.claim.flag |  |
| griefprevention.user.claim.command.flag.base |  |
| griefprevention.user.claim.command.flag.debug |  |
| griefprevention.user.claim.command.flag.player |  |
| griefprevention.user.claim.command.flag.group |  |
| griefprevention.user.claim.command.flag.reset |  |

# Admin
| Permission Node | Description |
| --------- | ----------- |
| griefprevention.admin.claim.command.adjust-claim-blocks |  |
| griefprevention.admin.claim.command.admin-mode |  |
| griefprevention.admin.claim.command.clear |  |
| griefprevention.admin.claim.command.permission-group |  |
| griefprevention.admin.claim.command.permission-player |  |
| griefprevention.admin.claim.command.debug |  |
| griefprevention.admin.claim.command.delete.base |  |
| griefprevention.admin.claim.command.delete.basic |  |
| griefprevention.admin.claim.command.delete.admin |  |
| griefprevention.admin.claim.command.delete-claims |  |
| griefprevention.admin.command.delete-admin-claims |  |
| griefprevention.admin.claim.command.list.admin | Allows to list about admin claims |
| griefprevention.admin.command.set-accrued-claim-blocks |  |
| griefprevention.admin.command.restore-nature.base |  |
| griefprevention.admin.command.restore-nature.aggressive |  |
| griefprevention.admin.command.restore-nature.fill |  |
| griefprevention.admin.command.reload |  |
| griefprevention.admin.claim.set-admin-flags |  |
| griefprevention.admin.claim.list.basic | Allows to list about basic claims |
| griefprevention.admin.claim.flag |  |
| griefprevention.admin.flag-defaults |  |
| griefprevention.admin.flag-overrides |  |
| griefprevention.admin.claim.wilderness |  |
| griefprevention.admin.claim.manage.options |  |
| griefprevention.admin.claim.command.ignore.base |  |
| griefprevention.admin.claim.command.ignore.basic |  |
| griefprevention.admin.claim.command.ignore.admin |  |
| griefprevention.admin.claim.command.ignore.wilderness |  |
| griefprevention.admin.claim.cuboid |  |
| griefprevention.admin.claim.resize.admin |  |
| griefprevention.admin.claim.resize.admin.subdivision |  |
| griefprevention.admin.claim.resize.basic |  |
| griefprevention.admin.claim.resize.basic.subdivision |  |
| griefprevention.admin.claim.override.resize |  |
| griefprevention.admin.claim.override.limit |  |
| griefprevention.admin.eavesdrop.signs |  |
| griefprevention.admin.command.unlock-drops |  |
| griefprevention.admin.no-pvp-immunity |  |

# Chat
| Permission Node | Description |
| --------- | ----------- |
| griefprevention.user.chat.command.ignore |  |
| griefprevention.user.chat.command.unignore |  |
| griefprevention.admin.chat.command.list |  |
| griefprevention.admin.chat.command.separate |  |
| griefprevention.admin.chat.command.unseparate |  |
| griefprevention.admin.chat.command.softmute |  |
| griefprevention.admin.chat.not-ignorable |  |
| griefprevention.admin.chat.spam-override |  |
| griefprevention.admin.chat.eavesdrop |  |

# Misc
| Permission Node | Description |
| --------- | ----------- |
| griefprevention.user.command.help |  |

# Trust
| Permission Node | Description |
| --------- | ----------- |
| griefprevention.user.claim.command.trust.access |  |
| griefprevention.user.claim.command.trust.container |  |
| griefprevention.user.claim.command.trust.build |  |
| griefprevention.user.claim.command.trust.permission |  |
| griefprevention.user.claim.command.trust.list |  |
| griefprevention.user.claim.command.trust.remove |  |
