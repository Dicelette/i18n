---
title: Result channels
description: Copy results into threads or a dedicated channel, context links, automatic deletion and hidden rolls.
sidebar_position: 4
---

These settings are in the **Rolls** tab of the dashboard, sections **Result threads & channel** and **Hidden rolls (GM)**.

By default, the bot copies ("logs") roll results into a thread named `🎲`, created in the channel where the roll was made.

:::info
If the roll is made in a thread starting with `🎲`, the result isn't copied anywhere else.
:::

## Result threads & channel

- **Disable result threads**: no copy is made. The options below disappear, and automatic deletion is disabled.
- **Roll results channel**: results are copied into this channel instead of an automatic thread.
- **Keep the command**: with [direct notation](../usage/message.md), your message is normally replaced by the result. With this option, it is kept and the bot replies to it.
- **Link to dice's context**: adds to the copy a link to the message before the roll (or to the roll itself if it isn't deleted), to find the scene again.
- **Link results to logs**: adds to the result a link to its copy.
- **Auto-deletion**: delay (in seconds, 0 to 3600, 180 by default) before the result is deleted in the original channel. `0` keeps it forever; the copy is always kept.

![Link to the context](/assets/rolls/config/context.png)

:::warning
If the context message is deleted, the link no longer works.
:::

## Hidden rolls

The **Hidden rolls (GM)** section enables the `hidden` option of the `/roll` and `/gm` commands, which hides a result from the other players.

Once **Enable** is checked, the result of a hidden roll is always sent as an [ephemeral message](https://support.discord.com/hc/en-us/articles/1500000580222-Ephemeral-Messages-FAQ): only the roller sees it. Then:
- **Send via DM** (checked): the result stays ephemeral only, no copy is kept.
- **Reception channel** (option unchecked): a copy of the result is sent to this channel, for example a GM-only channel.

<small>For more information on the syntax of the fields: [see the dedicated page](../introduction/format.mdx).</small>
