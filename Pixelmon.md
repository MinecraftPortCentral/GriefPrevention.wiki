## Claim configuration
#### Allow players to toss pokeballs and spawn their pixelmon
Stand in claim and enter following commands

* ```/cf projectile-impact-block pixelmon any true override```

This flag allows pixelmon projectiles to collide with any block. Without this flag, pokeballs will pass through blocks. The override argument at end forces this flag to be used in all claims of the type you are in. So if you are standing in an admin claim, all admin claims will have this applied.

* ```/cf projectile-impact-entity pixelmon any true override```

This flag allows pixelmon projectiles to collide with any entity. Without that flag, pokeballs will pass through entities like pixelmon and trainer npcs.

* ```/cf entity-spawn pixelmon:any true override```

This flag allows any pixelmon to spawn in the claim.