## General Structure

- `cogs/commands`: Where the main code for commands reside.
- `config`: Config parser.
- `migrations`: Handles database upgrades.
- `models`: Database ORM classes to map between Python and SQL.
- `tests`: Unit tests for some commands, still very WIP.
- `utils`: Some general shared utility functions.
- `karma`, `roll`, `printer`, `voting`: commands that have enough code to warrant a separate directory.

# Commands
Cogs are how Discord.py organizes commands, each file is a separate cog with separate functionality. If you don't know about cogs already, ask on Discord or go [some d.py docs](https://discordpy.readthedocs.io/en/stable/ext/commands/cogs.html). If you want to temporarily disable a Cog, comment out its line in `apollo.py` while developing.

## Welcome
Sends the welcome message to new users, which looks like this:

![image](https://user-images.githubusercontent.com/8903016/210141147-d4c7affc-58e2-43e7-a5c2-a3f9bf81e4ff.png)

### Functionality
- Draws the message template and random favourite thing from `resources/welcome_message.yaml`.
- Each category has a weight and a list of possible values.
- If membership verification (e.g. read the rules pop-up) is enabled, it waits until after that 

### Config
- `resources/welcome_message.yaml` for content
- `UWCS_welcome_channel_id` is the message to post this in
- `UWCS_roles_channel_id` is the role channel to mention in the message

## IRC
Ensures IRC users can use this bot too. *Apollo does not do the actual bridging.* 
IRC makes some parts of this more complex, e.g. we have both IRC and Discord users, text commands must be provided for

### Functionality
- Parses any IRC bot messages into a command

Some general notes on IRC
- We have a separate User class in the DB to a Discord user, ensure you are using the right one, some code is not clear which it requires.
- TODO more

### Config
- `UWCS_discord_bridge_bot_id` is the ID of the IRC bridging bot

- cogs.database
- cogs.parallelism
- cogs.channel_checker
- cogs.commands.admin
- cogs.commands.blacklist
- cogs.commands.counting
- cogs.commands.date
- cogs.commands.event_sync
- cogs.commands.flip
- cogs.commands.karma
- cogs.commands.lcalc
- cogs.commands.misc
- cogs.commands.quotes
- cogs.commands.rolemenu
- cogs.commands.reminders
- cogs.commands.announce
- cogs.commands.roll
- cogs.commands.roomsearch
- cogs.commands.say
- cogs.commands.tex
- cogs.commands.vote
- cogs.commands.widen
