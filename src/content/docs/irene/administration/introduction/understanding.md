---
title: Understanding Irene
description: An overview of Irene's chat, player, and moderation features
---

Irene combines chat formatting and player-facing chat tools with server-side moderation. Most features can be enabled or adjusted in the YAML files created in `plugins/Irene`.

## Chat and player features

- **Chat formats** in `config.yml` can be assigned by LuckPerms group and use [MiniMessage](https://docs.papermc.io/adventure/minimessage/format/). A `default` format is used when a player's group has no matching entry.
- **Private messages** use `/msg` and `/r`. Players can also ignore or unignore someone with `/ignore <player>`.
- **Pings and mentions** can notify players when their name is mentioned. Pings are disabled by default; enable them in `config.yml` before relying on them.
- **Emojis and item references** can turn configured text such as `:ender_pearl:` into an item display. Chat heads and customizable join and leave messages are also available.
- **Chat channels** are configured separately in `channels.yml`. The default setup includes a global channel, a local channel, and an example trade channel.

## Moderation

`moderation.yml` contains the word filter and message checks, including anti-caps, repeated-character (anti-flood), message-length, and spam checks. Private-message checks can be configured separately from public-chat checks. The file also controls whether a matching message is blocked or censored and what moderation action to take.

## Multi-server and integrations

Cross-server messaging is optional and disabled by default. When enabled, Irene can use Redis, NATS, RabbitMQ, or the Velocity relay to connect servers; the Velocity option requires Irene's separate Velocity plugin. See [Configuring Irene](./configuring) before enabling a network backend.

The optional Discord integration supports DiscordSRV and EssentialsDiscord. The shipped configuration marks this integration as not tested, so test it on your setup before enabling it. Floodgate and PacketEvents are needed for Irene's Geyser secure-profile chat feature; PacketEvents is also needed to disable chat reporting.