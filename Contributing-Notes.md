> See [Components](https://github.com/UWCS/apollo/wiki/Components) for a list of components with some notes about their operation

> See [Database Handling](https://github.com/UWCS/apollo/wiki/Database-Handling) for info on database migrations and changes

* When writing anything that needs to reply to a specific username, please do `from utils import get_name_string` and get the display string using this function, with the discord `Message` object as the argument (e.g. `display_name = get_name_string(ctx.message)`).
  * This will return either a discord username, formatted correctly, or an irc nickname depending on the source of the message.
  * This result can be used as normal in a format string e.g. `await ctx.send(f'Sorry {display_name}, that won't work.')`.
  * Using something like `ctx.reply` doesn't notify IRC users due to bridge limiations

* To handle IRC and Discord users, we have a 3rd type: Database users. It's kinda confusing what is needed where, and do ask if you need.
  * To get the Database user for a message's author (or similar), use `utils.get_database_user`.

* If you want to get a longer text field as input, use `async def cmd(self, ctx, [...], *, args: str)`, and the remaining text (after other arguments) will be consumed into the `args` parameter. We also recommend the `clean_content` converter to remove mentions, etc. however it has not been converted to a `Transformer` yet (needed for slash/hybrid commands), only a `Converter` (for text commands only).
  * For now, type the field as a string (as above), and manually call `clean_content` on it: `args = await clean_content().convert(ctx, args)`.
  * If you want to split this by words, use `.split()` or `shlex.split` if it is a shell-like style. 
  * If you want a list of words/phrases (e.g. poll options), I recommend `voting.splitutils.split_args`, which infers the delimiter from a list (`["\n", ";", ",", " "]` by default) and allows escaping them where necessary.

* We have a few more useful functions:
  * `utils.is_compsoc_exec_in_guild` decorator adds a check to the command that the author is exec only.
  * `utils.rerun_to_confirm` decorator, which gives a prompt to rerun the command to confirm intent (e.g. delete something important)
  * `announcement_utils.get_long_msg` for when you want a multiline input.
    * As slash commands don't allow multiple lines, it looks at the command arg first, then the message replied to, then if nothing, it sends a popup modal asking for input. 

* This project uses the Black Python formatter and isort.
  Before submitting your code for a PR, run `black .` and `isort .` on the root directory of this project to bring all of your up to spec for the code style guide.
  
* For testing CI locally, use [act-cli](https://github.com/nektos/act), although I have not found this a perfect replica.