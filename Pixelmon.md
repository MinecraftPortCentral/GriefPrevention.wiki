# IMPORTANT: Make sure you are using the latest build of LuckPerms which can be found 
here https://ci.lucko.me/job/LuckPerms/
These instructions will not work otherwise. PEX and PM currently do not handle the default user transient priority which causes issues with GP. Instructions on how to migrate to LP can be found here https://github.com/lucko/LuckPerms/wiki/Migration

## Claim configuration
#### Allow players to toss pokeballs and spawn their pixelmon
Stand in claim and enter following commands

* ```/cf projectile-impact-block pixelmon:occupiedpokeball minecraft:any true override```

This flag allows pixelmon pokeballs to collide with any minecraft block. Without this flag, pokeballs will pass through blocks. The override argument at end forces this flag to be used in all claims of the type you are in. So if you are standing in an admin claim, all admin claims will have this applied.

* ```/cf projectile-impact-entity pixelmon:any pixelmon:any true override```

This flag allows any pixelmon entity to collide with any pixelmon entity. Without that flag, pokeballs will pass through pixelmon entities such as trainer npcs.

* ```/cf entity-spawn pixelmon:any true override```

This flag allows any pixelmon to spawn in all claims of the type you are in. Only use this flag if you need it.