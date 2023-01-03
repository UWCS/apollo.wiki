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
Fetches events from the UWCS website iCal and syncs onto Discord

**Functionality**
- Is unfortunately limited to the short preview description instead of the rich text one through the iCal
- Records these events in DB, so subsequent calls edit the existing event instead of creating a new one
- Doesn't pick up on manually created events

## Flip
Flips a coin or picks from a set of options

**Functionality**
- Uses `shlex` to split options, unlike elsewhere in this project

## Karma
The big boy, allows adding or subtracting from the karma of topics (anything) with `<thing>++` or `<thing>--` in a message (<thing>+- also exists for neutral). 

**Functionality**
- Karma reasons are stored if the ++/-- is followed by `for` or `because` or a reason in brackets or quotes.
- Karma functionaility is split across quite a few files (`cogs/commands/karma`, `.../karma_admin`, `.../karma_blacklist`, `cogs/database`, `karma/karma`, `karma/parser`, `karma/transactions`) would be nice to organize some of these together in future.
- Channels with more traffic can be put into mini karma mode, where the feeback message is a single line instead of very long.
  - Can also ignore channels (in `karma_admin`) or blacklist topics (`karma_blacklist`)
- Karma parsing could be somewhat improved (see issues #28 #91), but it's already a monstrosity
- Various karma info and graphing commands also exist

**Configuration**
- `karma_cooldown` determines the cooldown time between the karma of a topic being changed (by anyone). This stops complete spam wars.
- `!admin minikarma <channel>`: toggle minikarma mode (shortened karma change report).
- `!admin channel <channel> [Ignore|Watch]`: setkarma detection ignoring a channel.
- `!blacklist <add|remove> <topic>`: add topic to the blacklist.

## Lambda Calculus (LCalc)
Lambda calculus interpreter and reducer. Another case of someone felt like writing a parser. This still needs converting to use hybrid/slash commands at some point.

## Misc
A set of alias commands for various memes and useful info. Sometime might be nice to create a more flexible `!alias` command to add these through Discord.

## Quotes
Allows quoting users and fetching these later. There is currently a PR to makes quotes more useful.

## Reminders
Allows users to get reminders through this bot. 

**Functionality**
- It periodically queries the DB for reminders that are due
- There is no reminder list or delete at the moment, these could be backported from Announcements

**Configuration**
- `reminder_search_interval` sets the interval between checks. Effectively the accuracy of the reminders.

## Role Menu
Functions similarly to the vote system. Creates a role menu with buttons (not reacts).

![image](https://user-images.githubusercontent.com/8903016/210370472-f78eb96a-accb-4b0e-a822-2990002f540b.png)

**Functionality**
- Button clicks toggle the role. 
  - It has been suggested to add a button that triggers an ephemeral message to each user showing their current roles and allowing toggling them.
- Each menu can either be limited to one role, or allow arbitrarily many per user.
- It automatically adds placeholder line to the message when a button is added. This can be edited (or removed)
- On bot startup, the buttons for each menu need to be re-set to connect the interactions.

**Configuration**
- `!roles set_msg` sets the body of the message -- will check replies or modal
- Note `UWCS_roles_channel_id` is for the welcome message only, and nothing here.

## Roll
Rolls (a set) of dice. Very flexible on arithmetic operations and nesting rolls.

**Functionality**
- The full parser is in `/roll/` and consists of `parser` (parses the text into tokens), `ast` (constructs and evaluates the tree of operations), and `exceptions` (possible errors in the command). 
  - These are all called from `cogs/commands/roll` and evaluation is handled in a separate thread to avoid particularly complex expressions causing problems.

## Roomsearch
Brings together various Warwick APIs to lookup rooms and locations.

**Functionality**
- Unfortunately these mappings are not well defined, and are sourced from various Warwick projects
- Borrows the [campus map](https://campus.warwick.ac.uk/) API, it has a static single auth token for its API, which we have also borrowed.
- `resources/rooms/source/README.md` describes the full process of refreshing these mappings
  - Room info from ITS, Tabula to Sciencia (timetable) from Tabula source code, timetable name to timetable URL mapping from timetable reports interface. 
  - Most of these steps have custom mappings since they are incomplete somewhere.

**Configuration**
- Custom mappings for each stage of the Map API -> Tabula Name -> Sciencia (timetable) name -> Timetable URL exist
- The structure of those files is a bit of a mess, but most only need to be considered when updating the mappings.

## Say
Gets the bot to repeat something.

## Tex
Renders a LaTeX expression

**Functionality**
- It is recommended to wrap the input in backticks (code), but this can handle any combination of backticks and dollars (LaTeX math markers)
- In fact, can even handle mixing maths and text: `!tex try $a+b$ this $c+d$`
- Uses https://latex.codecogs.com/ to render, then masks the black and white into Discord bg grey and white.

## Vote
Supports votes and polls. Some painful complexity to allow polls over Discord's limit of 25 buttons per message. Originally taken from [ericthelemur/VoteBot](https://github.com/ericthelemur/VoteBot)

TODO Write this mess up see [voting/README](https://github.com/UWCS/apollo/tree/master/voting#readme) for now

## Widen
Replaces the contents of the message with wide versions of characters and larger spacing.

## Unused
**print_tools**: Gave information about the society's 3D printing services, but 3D printer hasn't been working for ages
**verify**: We used to give a verified role to society members, but this is entirely unecessary and is exclusionary to new joiners.
