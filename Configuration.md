# Oxygen: Daily Rewards Configuration

General configuration information: [link](https://github.com/AustereTony-MCMods/Oxygen-Core/wiki/Configuration)

File structure:

![](https://github.com/AustereTony-MCMods/Oxygen-Daily-Rewards/blob/info/wiki/images/daily_rewards_config.png)

Parameters:

 Client
 - "region_id" - [string] - identifier of the time zone in which the client is located (eg: "Europe/Moscow" or "UTC+3")
 - "date_time_formatter_pattern" - [string] - not used (0.10.0)

 Server
 - "region_id" - [string] - identifier of the time zone in which the server is located (eg: "Europe/Moscow" or "UTC+3") 

The time zone identifier is used to correctly determine the time zone in which the server is located and further work with time stamps. If you want the server to use a specific time zone, then you must specify it (https://en.wikipedia.org/wiki/List_of_tz_database_time_zones). If you do not specify a time zone, then the default time zone defined by the system will be used.
 - "reward_time_offset_hours" [int] - daily reward time offset in hours

By default, rewards are available from 00:00:00 to 23:59:59. By specifying an offset, you will shift the time by the specified number of hours ahead (example: an offset of 10 hours - the reward time: from 10:00:00 this day to 09:59:59 of the next day).
 - "maximum_rewards_amount_per_month" [int] - number of days for which a player can receive a reward

Allows you to limit the number of daily rewards received within one month. This value can be overridden by privilege.