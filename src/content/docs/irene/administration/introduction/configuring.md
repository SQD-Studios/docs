---
title: Configuring Irene
description: Configure Irene's chat, moderation, channels, and messaging
---

Irene creates four main YAML files in `plugins/Irene`. Edit the relevant file and keep its YAML indentation intact. A full server restart is the safest way to apply changes across all files; `/irene reload` is also available for the main Irene configuration.

## `config.yml`

This file controls chat formatting, player features, integrations, and network messaging.

### Chat formats and MiniMessage

Set `chat-formats.enabled` to control formatted chat. Under `chat-formats.formats`, add a format for each LuckPerms group name and keep a `default` entry as the fallback. Format strings support MiniMessage and placeholders such as `%prefix%`, `%name%`, `%suffix%`, and `%message%`.

Player-supplied MiniMessage formatting is disabled by default. The `minimessage-formatting` option accepts `NON_INTERACTABLE`, `FORMATTED_TEXT`, or `DEFAULT`; other values disable it. The shipped config warns that allowing player formatting can create opportunities for social manipulation. Consider using the emoji and item options instead if players only need to insert supported symbols or item references.

### Player features

- `private-message` enables private messages, sets their format, and configures the command names and aliases. The default commands are `/msg` (aliases `/w`, `/message`, and `/whisper`) and `/r` (alias `/respond`).
- `pings.enabled` is `false` by default. Configure the ping character, highlight color, sound, and toggle command under `pings`.
- `emojis.enabled` controls emoji replacements. The default delimiter is `:`; `emojis.items`, `emojis.player-heads`, and `emojis.current-item` control item and head references.
- `chat-heads`, `join-message`, `first-join-message`, and `join-and-leave-messages` control the related chat and join display options.

### Integrations and network messaging

`discord-integration.enabled` is `false` by default and requires DiscordSRV or EssentialsDiscord. For Bedrock players, `geyser.secure-profile-bypass` requires both Floodgate and PacketEvents. `disable-chat-reporting` also requires PacketEvents and affects features that rely on secure chat messages.

To configure cross-server messaging, set `messaging.enabled: true` and choose `REDIS`, `NATS`, `RABBITMQ`, or `VELOCITY` in `messaging.database`. Provide the matching connection settings for your backend on each server. The `VELOCITY` backend requires the separate Irene Velocity relay plugin. `messaging.cross-server-channels` controls whether channel messages are shared across servers; it defaults to `true` when messaging is enabled.

## `moderation.yml`

The `moderation` section enables or disables checks. Add word-filter entries under `moderation.word-filter`; each entry can include patterns, exclusions, a block-message setting, a player-facing message, and an action. Supported action values in the generated config are `MUTE`, `KICK`, and `BAN`; use another value such as `none` to disable the action. A duration of `-1` means permanent where the action supports a duration.

The `checks` section contains anti-caps, anti-flood, limited-length, and spam settings. Each check can block a message, display its configured reason, and optionally apply an action. `private-messaging` has its own enabled flag and selectable checks, so public-chat checks do not automatically determine private-message behavior.

## `channels.yml`

Set `enabled` to control channels and `default-channel` to choose the starting channel. Each channel has a `set-command` used with the root command (default `/channel`). The generated file includes a `local` channel with a default radius of 10 blocks and sample `global` and `trade` channels under `custom-channels`. Custom channels can be enabled, renamed, formatted with `display-name`, given an entry message, and restricted with a permission.

## `broadcast.yml`

`broadcast.format` sets the format for messages sent with `/broadcast <message>`. Repeated broadcasts are configured under `repeated`: `every-s` is the interval in seconds and each entry under `messages` has a message and a `chance` value.
