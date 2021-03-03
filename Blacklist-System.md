This bot includes a blacklist system. It will prevent any user from using any of the commands, and will not give them cookies if they enter one of the phrases.

The blacklisted users are saved to a file called `blacklist.json`.

### Blacklisting:
Run the blacklist command.
```
🍪 blacklist >(user id)
```
(include the leading `>`)

### Unblacklisting:
Run the unblacklist command:
```
🍪 unblacklist >(user id)
```

If you want a list of users that are blacklisted, check the `blacklist.json` file.

## Troubleshooting
### I can't add people to the blacklist! It is complaining about JSON parsing/array push.
This means that you tampered with the blacklist file. If your blacklist is empty, make sure the file is an empty array. (`[]`)

If there are any other issues, feel free to contact me!