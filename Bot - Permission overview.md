# Permission Overview

In this page we look at who can run which commands. This is important to not cause any data leaks or unwanted actions through the bot.

## Everyone

These commands are seen as non-critical and can be run by everyone.

- `help`
- `ping`
- `avatar`
- `about`

## Teammembers

Only runable when they are a team member in a participating server:

- `lookup`
- `warn`
- `alias`

## Ban Members - Permission

These commands require Ban Members permissions by the user.

- `ban`

## Manage Server - Permission

These commands require Manage Server permissions by the user.

- `guild`
- `checkallusers`

## Maintainer

Maintainers are admins and team members that maintain the bot.

- `guildmgr`
- `maintainer`
- `syncbans`
- `broadcast`

## Owner

Only the owner of the bot can run these commands as they are highly critical.

- `eval`
