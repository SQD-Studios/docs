---
title: Commands
description: Irene player and administrator commands
---

## Player commands

| Command | Description |
| --- | --- |
| `/msg <player> <message>` | Send a private message. The default aliases are `/w`, `/message`, and `/whisper`. |
| `/r <message>` | Reply to the most recent private-message conversation. The default alias is `/respond`. |
| `/ignore <player>` | Toggle whether messages from a player are ignored. |
| `/channel <channel>` | Switch to a channel. The root command and channel names are configurable in `channels.yml`; the generated defaults include `global`, `local`, and `trade`. |
| `/pingtoggle` | Toggle whether you receive ping notifications. The default alias is `/toggleping`; pings must be enabled in `config.yml`. |

Private messaging, ignoring, channel selection, and ping toggling can each be disabled or reconfigured in the YAML files. See [Configuring Irene](/irene/administration/introduction/configuring/).

## Administrator commands

| Command | Description | Permission |
| --- | --- | --- |
| `/irene reload` | Reload Irene's main configuration. Restart the server to ensure changes to all YAML files are applied. | `irene.admin.reload` |
| `/irene spy` | Toggle viewing private messages. Treat access as sensitive. | `irene.admin.spy` |
| `/irene clear` | Clear the chat. | `irene.admin.clear` |
| `/irene preview <group> <message>` | Preview a chat message using the specified LuckPerms group format. | `irene.admin.preview` |
| `/irene regex <text>` | Generate a regular expression from text and show a copy button. | `irene.admin.regex` |
| `/broadcast <message>` | Send a formatted server-wide broadcast. | `irene.broadcast` |