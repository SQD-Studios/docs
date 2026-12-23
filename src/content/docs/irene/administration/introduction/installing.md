---
title: Installing Irene
description: Install Irene on a Paper or Folia server
---

Irene is a Paper chat plugin and declares support for Folia. The plugin descriptor targets the Paper API version `1.21.11`; use a compatible server build.

## Dependencies

| Plugin | Required | Notes |
| --- | --- | --- |
| [LuckPerms](https://luckperms.net/) | Yes | Irene uses LuckPerms for group-based chat formats. |
| PlaceholderAPI | No | Optional integration. |
| DiscordSRV | No | Optional Discord integration. |
| EssentialsDiscord | No | Optional Discord integration. |
| LiteBans | No | Optional dependency. |
| Floodgate | No | Used with PacketEvents for the Geyser secure-profile chat feature. |
| PacketEvents | No | Used for Geyser chat support and disabling chat reporting. |

## Installation

1. Download the Irene plugin jar from [Modrinth](https://modrinth.com/plugin/irene) or the [GitHub repository](https://github.com/SQD-Studios/Irene).
2. Install LuckPerms, which Irene requires.
3. Place the Irene jar in your server's `plugins` folder.
4. Start or restart the server. Irene creates its configuration files in `plugins/Irene`.

Install optional plugins only if you plan to use the features that depend on them. After installation, see [Configuring Irene](../configuring) to adjust the generated YAML files.