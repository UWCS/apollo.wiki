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

**Functionality**
- Draws the message template and random favourite thing from `resources/welcome_message.yaml`.
- Each category has a weight and a list of possible values.
- If membership verification (e.g. read the rules pop-up) is enabled, it waits until after that 

**Config**
- `resources/welcome_message.yaml` for content
- `UWCS_welcome_channel_id` is the message to post this in
- `UWCS_roles_channel_id` is the role channel to mention in the message

## IRC
Ensures IRC users can use this bot too. *Apollo does not do the actual bridging.* 
IRC makes some parts of this more complex, e.g. we have both IRC and Discord users, text commands must be provided for

**Functionality**
- Parses any IRC bot messages into a command

Some general notes on IRC
- We have a separate User class in the DB to a Discord user, ensure you are using the right one, some code is not clear which it requires.
- TODO more

**Configuration**
- `UWCS_discord_bridge_bot_id` is the ID of the IRC bridging bot


## Database
Creates user objects in database and dispatches Karma checks on message.

**Functionality**
- Originally logged messages and edits as well, perhaps refactor into main karma file now.

## Channel Checker
Checks if channel order has been changed by accident. Sends a warning message on change.

**Functionality**
- Polls for changes on intervals and checks the diff of the order. 
- Sends a message to an exec channel with a warning
- This is one thing that Discord doesn't have an audit log entry or perms for

**Configuration**
- `UWCS_exec_spam_channel_id` sets the channel to send the warning message to
- `channel_check_interval` sets the period of the checking - keep somewhat large so multiple purposeful changes are limited to one message.

## Parallelism
Thread pool manager used for `!roll` and (used to be) others

## Announce
Allows exec to make scheduled announcements. Will post through a webhook if possible.

**Functionality**
- Mostly ripped off from the existing Reminder system and Minesoc's announcements
- Getting the announcement content is a bit of a mess, since we need to allow multi-line announcements
  - Slash commands don't do multiple lines, so use a pop-up as a backup case for these. Prefers message content or replying to a message with the command.
- Has some Markdown like formatting - if the correct fonts are included, it will render titles as images with the font
- It also handles splitting it into multiple messages and inserting images with a line starting with `IMG <link>`

**Configuration**
- `announcement_search_interval` sets the interval for checking for announcement times passing
- `announcement_impersonate` whether the bot should post through a Webhook and appear like the original author

## Counting
Everyone's favourite counting game

**Functionality**
- Records runs and highest numbers reached by user

## Date
Fetches the date and time in Discord timestamp formats

**Functionality**
- Day of the week, date, time, time until (and more through `!timestamps`)
- Discord has various options for rendering a timestamp (see https://hammertime.cyou/en-GB), this gives easy access to them.

## Event Sync


- cogs.commands.event_sync
- cogs.commands.flip
- cogs.commands.karma
- cogs.commands.admin
- cogs.commands.blacklist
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
