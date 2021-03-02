## Prerequisites
 - some modern version of `nodejs`.
 - discord application w/ bot
 - token of bot
 - yarn (optional)

## Starting the bot
This bot wasn't really meant for production (and the code looks like some 2 year old made it), but if you *really* want to start it, you need to make a `.env` file with the following contents:
```sh
TOKEN=<insert the token from your bot here>
```
(don't include the `>` / `<`'s)

Then, install the dependencies using `yarn` or `npm i`.

Then run `node index.js` (i know, very complex)
If the bot says that it logged in, then you're good!

## Configuration
**YOU DON'T NEED TO RESTART THE BOT FOR CONFIG CHANGES!**

To configure the bot, edit the `./config.json` file to your likings. Make sure to edit the admin array to include your discord id.

All of Cookie-Bot's chat commands are prefixed by the 🍪 emoji. You can write `:cookie:` in Discord.

To reload the bot, run the `🍪 reload` command. (the space between the cookie and reload is optional!) This will completely reload the configuration, phrases, emoji, and blacklist files.

## TROUBLESHOOTING!
### `MODULE NOT FOUND SOMETHING BLAH BLAH BLAH`
You didn't install the dependencies.

### Pterodactyl doesn't detect that it started.
In the `.env` file, add a new line:
```sh
PTERODACTYL_SUPPORT=true
```
**NOTE:** if you want to disable it, it is *better to delete the line than set it to false!*

***

For anything else, feel free to contact me on Discord (MoonBarc#0001, id: `285810061672972290`) or open an issue!