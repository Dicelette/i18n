---
title: My account
sidebar_position: 5
---

The **My account** page of the [dashboard](https://dashboard.dicelette.app/account) (profile menu, top right) gathers the settings tied to your Discord account, independently of any server. It has three tabs.

## Roll display

![My account](../../assets/v6/compte-affichage.png)

Your own [roll display](../display.md) (simple mode or advanced template, verdict words, dice symbols…).

:::important
It **only** applies when you roll outside a server with the bot: in direct messages, group chats, or on a server without the bot where you added it to your account. On a server with the bot, the server's display always applies, so every player sees the same thing.
:::

## Player

The same fields as the [Personal](./index.md) tab of a server:
- Options (custom formula, comment prefix…) are **defaults everywhere**, including servers where you didn't set them. The value set on a server takes priority.
- [Snippets](./snippets.md) and [attributes](./attributes.md) only apply **outside** servers with the bot.

:::info
[Editing comments by reply](./comment_prefix.md) only works on servers with the bot: elsewhere, Discord doesn't send the messages to the bot.
:::

## My data

- **Export my data**: downloads everything the bot keeps about you (account settings, per-server settings and critical statistics).
- **Delete my data**: permanently deletes this data, after confirmation.

Character sheets belong to the servers and aren't affected: see [Deletion](../../sheet/edits/deletion.md).
