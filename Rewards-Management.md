# Rewards Management

When you start the game for the first time in the "./minecraft/config/oxygen/data/server/daily rewards/" folder, monthly rewards data files will be generated. By default, an emerald is used as a reward for each day.

File structure:

![](https://github.com/AustereTony-MCMods/Oxygen-Daily-Rewards/blob/info/wiki/images/rewards_file_structure.png)

The reward data file is an array of json objects. The number of objects depends on the length of the month, for February there are 29 entries. The order of rewards is determined by the index of the object in the array (the "day" field is not taken into account, it was created for convenience).

Reward object properties:

- "day" - day of the month for which the reward will be granted (not taken into account, created for convenience)

- "type" - reward type

Two types are currently available: "ITEM" and "CURRENCY".

- "description" - inscription under reward icon

The inscription is designed to briefly describe the reward (“item” or “currency”) for ease. A specific value ("Item") or a localization key ("oxygen_dailyrewards.description.item") can be used.

- "amount" - amount of reward

- "special" - unique reward flag

The flag can be used to demonstrate the value of the reward (if "true", a star will be displayed in the upper right corner of the reward widget).

The last parameter depends on the type of reward:

- **ITEM** - "itemstack" json object with item data

The data of any item can be obtained in the game with the chat command, for more details see the "Commands" section.

- **CURRENCY**: - "currency_index" primitive, indicating currency index