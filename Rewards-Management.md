# Rewards Management

When you start the game for the first time in the "./minecraft/config/oxygen/data/server/daily rewards/" folder, monthly rewards data files will be generated. By default, an emerald is used as a reward for each day.

File structure:

![](https://github.com/AustereTony-MCMods/Oxygen-Daily-Rewards/blob/info/wiki/images/rewards_file_structure.png)

The reward data file is an array of json objects. The number of objects depends on the length of the month, for February there are 29 entries. The order of rewards is determined by the index of the object in the array (the "day" field is not taken into account, it was created for convenience).

Reward object properties:

- "day" - day of the month for which the reward will be granted (not taken into account, created for convenience)

- "type" - reward type

Two types are currently available: "ITEM", "CURRENCY" and "COMMAND".

- "description" - inscription under reward icon

The inscription is designed to briefly describe the reward (“item” or “currency”) for ease. A specific value ("Item") or a localization key ("oxygen_dailyrewards.description.item") can be used.

- "amount" - amount of reward (not used for "COMMAND" type)

- "special" - unique reward flag

The flag can be used to demonstrate the value of the reward (if "true", a star will be displayed in the upper right corner of the reward widget).

- "itemstack" (only for "ITEM" type) - json object with item data

The data of any item can be obtained in the game with the chat command, for more details see the "Commands" section.

- "currency_index" (only for "CURRENCY" type) - primitive, indicating currency index

- "tooltip" (only for "COMMAND" type) - text will be displayed when you hover over the reward icon

- "icon" (only for "COMMAND" type) - image to be used as a reward icon

The image width should be a multiple of 48 pixels (small widget) or 96 pixels (large widget). The higher the resolution, the better the quality. Images should be located in the ".minecraft/config/oxygen/data/server/ daily rewards/icons/" folder.

- "commands" (only for "COMMAND" type) - string containing commands for the console

Commands must begin with a slash "/" and be separated by a semicolon ";". Pointers: "@p" is the player’s nickname, "@pX" is the player’s coordinate in X, "@pY" is the player’s coordinate in Y, "@pZ" is the player’s coordinate in Z.