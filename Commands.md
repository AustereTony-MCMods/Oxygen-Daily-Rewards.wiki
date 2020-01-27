# Oxygen: Daily Rewards Commands

Module commands are registered as arguments to the Core commands: "/oxygenc", "/oxygens" and "/oxygenop".

### Server - Operators

**Serialize item data:** "/oxygenop dailyrewards -write-stack {file name}"

This command will help you to get special json-serialized data of item for rewards management files. It properly serialize all NBT and Forge Capabilities data of the held item. The file with specified name will be created in "./minecraft/config/oxygen/data/server/daily rewards/itemstack/" directory.

**Reload daily rewards:** "/oxygenop dailyrewards -reload-rewards"

### Server - Players

**Claim daily reward:** "/oxygens dailyrewards -claim"

This command can be used to receive daily reward without using the daily rewards menu.
 
### Client

**Open the daily reawards menu:** "/oxygenc dailyrewards"