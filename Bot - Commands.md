
# Commands

Here we go in depth of every command and what arguments are needed. The commands are sorted after importance with the least important one at the top and the most critical one at the bottom. To check what commands you can actually run, please refer to the [Permission Overview](https://github.com/FlippedCode/agent-black/wiki/Bot---Permission-overview).

Required arguments are outlined with `<>` brackets and optional arguments are outlined with `[]` 
brackets. Please also note, that your prefix may vary in the server you are using the command. Here we use simply the default prefix: `a!`
Example: `a!maincomamnd subcommand <requieredArgument> [optionalArgument]`

## Help

Shows a list of commands.

`a!help`

## Ping

Shows API and bot latencies.

`a!ping`

## Avatar

Retrieves the profile picture of the provided user ID.

`a!avatar [userID]`

## About

Displays some information about the bot.

`a!about`

## Lookup

Uses the Discord API and the bot's database to lookup user information. It also shows bans and warns recorded for the user.

`a!lookup`

`a!lookup [userID]`

`a!lookup [userTag]`

`a!lookup [userMention]`

`a!lookup [userSerch]`

## Warn

Warns other servers about a specific user. This command can be used for minor infractions.

`a!warn add [userID] [reason]`

`a!warn edit [warnID] [updatedReason]`

## Alias

Add an alias for second accounts. This helps the bot to warn other servers better, by linking 2 accounts together.

`a!alias [userID1] [userID2]`

## Ban

Bans a user by ID with reason. Also useful to use, when the user already left the server.

`a!ban [userID] [reason]`

## Guild

This command is to manager your server.

Setup your server to work with the bot.

`a!guild setup [logChannelID] [teamRoleID]`

Disable the bot, so it no longer functions. (Mostly used to reset the channels)

`a!guild disable`

Enable the bot, if the setup has been already completed before.

`a!guild enable`

Get some insight about the current configuration and synced bans

`a!guild stats`

## Check all users

Checks all users in current server, if found on ban list. Warning, this can spam a channel for some minutes. Its advised to run in a log channel used for the bot.

`a!checkallusers`

## Guild Manager

Manages guilds. [MAINTAINER ONLY]
> WIP
`a!guildmgr add [serverID]`

`a!guildmgr remove [serverID]`

`a!guildmgr info [serverID]`

`a!guildmgr block [serverID]`

## Maintainer

Manages the maintainers. [MAINTAINER ONLY]

`a!maintainer add [userID]`

`a!maintainer remove [userID]`

`a!maintainer info [userID]`

## Sync Bans

Adds all bans from a specific server. [MAINTAINER ONLY]

`a!syncbans [serverID]`

## Broadcast

Broadcasts a message to all servers log channels. Mostly used to announce new bot versions.

`a!broadcast [message]`

## Eval

Command used to run snippets of code. [OWNER ONLY]

`a!eval [codeline]`
