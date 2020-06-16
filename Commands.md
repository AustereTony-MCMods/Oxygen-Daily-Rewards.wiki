# Oxygen: Daily Rewards Commands

Module commands are registered as arguments to the Core commands: "/oxygenc", "/oxygens" and "/oxygenop".

### Server - Operators

**Reload daily rewards:** "/oxygenop dailyrewards -reload-rewards"

**Reset status "received" for the last received reward:** "/oxygenop dailyrewards -reset-latest-reward {target}"

**Setting the number of rewards received (days for which rewards have been received):** "/oxygenop dailyrewards -set-days-rewarded {target} {value}"

### Server - Players

**Claim daily reward:** "/oxygens dailyrewards -claim"

This command can be used to receive daily reward without using the daily rewards menu.
 
### Client

**Open the daily reawards menu:** "/oxygenc dailyrewards"