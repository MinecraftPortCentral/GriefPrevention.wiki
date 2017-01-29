## Claim configuration
#### Allow players to toss occupied pokeballs and spawn their pixelmon
Stand in claim and enter following commands

* ```/cf projectile-impact-block pixelmon:occupiedpokeball minecraft:any true override```

This flag forces all claims to allow occupied pokeballs to collide with any minecraft block. Without this flag, pokeballs will pass through blocks. The override argument at end forces this flag to be used in all claims of the type you are in. So if you are standing in an admin claim, all admin claims will have this applied.

* ```/cf projectile-impact-entity pixelmon:any pixelmon:any true override```

This flag forces all claims to allow any pixelmon entity to collide with any pixelmon entity. Without that flag, pokeballs will pass through pixelmon entities such as trainer npcs.

#### Allow players to toss empty pokeballs

* ```/cf projectile-impact-block pixelmon:pokeball minecraft:any true override```

This flag forces all claims to allow empty pokeballs to collide/impact with any minecraft block.

* ```/cf entity-spawn minecraft:player pixelmon:pokeball true override```

This flag forces all claims to allow empty pokeballs to be spawned by players

* ```/cf item-spawn pixelmon:pokeball pixelmon:any true override```

This flag forces pokeballs to be able to spawn itself as an item when it hits the ground.


#### Allow players to interact with Pixelmon NPCs

* ```/cf interact-entity-secondary pixelmon:any true```

This flag allows players to interact with all Pixelmon NPCs, with the exception of traders.

* ```/cf interact-entity-secondary pixelmon:trader true```

This flag allows players to interact with Pixelmon traders.


#### Allow any pixelmon to spawn (Optional)

* ```/cf entity-spawn pixelmon:any true override```

This flag allows any pixelmon to spawn in all claims of the type you are in. Only use this flag if you need it.

### Note: If you do not want to force allow in all claims, remove override argument at end.
### Note: For wilderness claim, do not use override at end since there can only be 1 wilderness claim per world.