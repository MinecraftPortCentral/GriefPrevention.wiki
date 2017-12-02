GriefPrevention's default config offers extended customization for your server. Below is a breakdown of all default variables for your convenience. 

# Claims
| Variable | Description | Default Value |
| --------- | ----------- | ----------- |
| accesstrust-commands | The list of slashcommands requiring access trust when in a claim. | NULL |
| auto-claim-radius | Radius used for auto-created claims. | 4 |
| auto-nature-restore | Whether survival claims will be automatically restored to nature when auto-deleted. | FALSE |
| bank-tax-system | Whether to enable the bank/tax system for claims. | FALSE |
| bank-transaction-log-limit | Limit of the bank backlog. | 60 |
| claims-mode | The mode used when creating claims. | 1 |
| cleanup-task-interval | The interval in minutes for restoring blocks in an expired claim. | 5 |
| deliver-manuals | Send players manuals on claim creation. | FALSE |
| investigation-tool | The item used to investigate claims with a right-click. | "minecraft:stick" |
| modification-tool | The item used to create/resize claims with a right click. | "minecraft:golden_shovel" |
| tax-apply-hour | The specific hour in day to apply tax to all claims. | 12 |

# Economy
| Variable | Description | Default Value |
| --------- | ----------- | ----------- |
| claim-block-cost | Cost to purchase a claim block. Set 0 to disable. | 0.0 |
| claim-block-sell | Return on a sold claim block. Set 0 to disable. | 0.0 |

# General
| Variable | Description | Default Value |
| --------- | ----------- | ----------- |
| admin-sign-notifications | Enable sign notifications for admins. | FALSE |
| admin-whisper-commands | List of whisper commands to eavesdrop on. | NULL |
| admin-whisper-notifications | Enable whisper notifications for admins. | FALSE |
| admin-whisper-commands | Whether whispered messages will broadcast to administrators in game. | NULL |
| admin-whispers | List of whisper commands to eavesdrop on. | FALSE |
| chat-rules-enabled | Whether chat should be monitored and filtered by rules. | FALSE |
| limit-pistons-to-claims | Whether pistons are limited to only move blocks located within the piston's land claim. | FALSE |
| limit-sky-trees | Whether players can build trees on platforms in the sky. | TRUE |
| limit-tree-growth | Whether trees should be prevented from growing into a claim from outside. | FALSE |
| limit-sky-trees | Whether players can build trees on platforms in the sky. | TRUE |
| max-claim-inspection-distance | The max claim inspection block distance. | 100 |
| max-players-per-ip | How many players can share an IP address. | 3 |
| protect-item-drops-death-non-pvp | Whether players' dropped on death items are protected in non-pvp worlds. | TRUE |
| smart-ban | Whether to ban accounts which very likely owned by a banned player. | FALSE |


