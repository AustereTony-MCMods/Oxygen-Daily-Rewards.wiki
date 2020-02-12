# Oxygen: Daily Rewards Configuration

General configuration information: [link](https://github.com/AustereTony-MCMods/Oxygen-Core/wiki/Configuration)

File structure:

![](https://github.com/AustereTony-MCMods/Oxygen-Daily-Rewards/blob/info/wiki/images/daily_rewards_config.png)

Parameters:

 Server

 - "reward_time_offset_hours" [int] - daily reward time offset in hours

By default, rewards are available from 00:00:00 to 23:59:59. By specifying an offset, you will shift the time by the specified number of hours ahead (example: an offset of 10 hours - the reward time: from 10:00:00 this day to 09:59:59 of the next day).
 - "maximum_rewards_amount_per_month" [int] - number of days for which a player can receive a reward

Allows you to limit the number of daily rewards received within one month. This value can be overridden by privilege.