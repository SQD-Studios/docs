---
title: Permissions
description: Irene permissions and their default access
---

Irene declares the following permissions in its plugin descriptor. `OP` means the permission is granted to operators by default; `Everyone` means it is granted to all players unless changed by a permissions plugin.

## Administrator permissions

| Permission | Default | Description |
| --- | --- | --- |
| `irene.admin` | OP | Parent permission; includes the admin child permissions listed below. |
| `irene.admin.spy` | OP | Use `/irene spy` to toggle private-message spying. |
| `irene.admin.reload` | OP | Use `/irene reload`. |
| `irene.admin.clear` | OP | Use `/irene clear`. |
| `irene.admin.preview` | OP | Use `/irene preview`. |
| `irene.admin.regex` | OP | Use `/irene regex`. |
| `irene.broadcast` | OP | Use `/broadcast`. |

The `irene.admin` parent permission grants its child permissions. Assign narrower child nodes instead if an administrator should only have selected Irene tools.

## Player permissions

| Permission | Default | Description |
| --- | --- | --- |
| `irene.pingtoggle` | Everyone | Use the configured ping-toggle command. |

## MiniMessage bypass permissions

These permissions default to `false` and correspond to the player-formatting modes in `config.yml`. Only grant them when allowing the related bypass behavior.

| Permission | Default |
| --- | --- |
| `irene.minimessage.bypass.default` | false |
| `irene.minimessage.bypass.noninteractable` | false |
| `irene.minimessage.bypass.formattedtext` | false |