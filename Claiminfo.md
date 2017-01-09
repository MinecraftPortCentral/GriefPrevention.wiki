`/claiminfo` will show you information about a claim and allows to change a few claim specific settings.

Example output (`*clickable*`) :
```
*Admin Settings*
Name : Blood's Claim
Owner : bloodmc
Type : 2D *BASIC* (262144 blocks )
Accessors : none
Builders : phit
Containers : none
Managers : none
Greeting : Welcome to my claim
Farewell : byee
World : world
Created : Sat Jan 07 11:05:06 CET 2017
LastActive : Mon Jan 09 17:30:06 CET 2017
UUID : 722d787a-64bb-40f9-97d5-5428474249db
NorthCorners : NW : *(512, 65, 0)* NE : *(1023, 65, 0)*
SouthCorners : SW : *(512, 65, 511)* SE : *(1023, 65, 511)*
```

## Admin Settings
When you have control over claim a admin settings button will appear at the top of the claiminfo output.
### DenyMessages
If set to `OFF` players won't see a warning message when trying to do things they don't have permissions/flags for.
### ClaimExpiration
If set to `OFF` the claim won't be affected by claim expiration.
### FlagOverrides
If set to `OFF` the claim ignores flag overrides for its claim type.
### PvPOverride
Overrides the dimensions PvP settings from the Sponge config. It has three states:  

`TRUE` - enables PvP in the claim  
`FALSE` - disables PvP in the claim  
`UNDEFINED` - uses the setting defined in the Sponge config  