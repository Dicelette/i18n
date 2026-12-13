---
title: OOC message deletion
description: Automatic deletion of out-of-character messages in specific channels.
sidebar_position: 10
---

The **OOC's message deletion** section of the **Server** tab of the dashboard sets up the automatic deletion of out-of-character (OOC) messages in chosen channels.

:::info
This helps keep immersion in roleplay channels by deleting OOC messages after a delay.
:::

## Configuration

- **Enable**: enables the deletion.
- **Prefix** and **Suffix**: characters around an OOC message, for example `((` and `))` for `((ooc message))`. The generated regex is shown under the fields.
- **Advanced mode (direct regex)**: replaces prefix and suffix with a hand-written **OOC detection regex** (for example `^\(\(.*\)\)$`). It must start with `^` and end with `$`.
- **Delay before deletion**: time, in seconds, before the message is deleted.
- **Monitored channels/categories**: channels, categories, forums or threads where deletion is active (at least one, 25 at most).
- **OOC forward channel** (optional): channel where messages are copied before deletion. Without a channel, they are simply deleted.
- **Thread mode**: messages are copied into a thread created in the original channel (like [result threads](./threads.md)), instead of the forward channel.

:::warning
Regular expressions can delete messages you didn't intend to. Prefer prefix and suffix if you aren't comfortable with regex.
:::

## Examples

:::example
- **Prefix** `(((`, **suffix** `)))`, delay `120`: deletes messages wrapped in `(((` and `)))` after 2 minutes, without a copy.
- **Prefix** `-`, **suffix** `-`, delay `180`, forwarded to `#ooc`: copies `-ooc message-` to `#ooc` then deletes it after 3 minutes.
- **Regex** `^\(ooc::(.*)\)$`, delay `60`: deletes messages like `(ooc:: message)` after one minute.
:::

To disable the feature, uncheck **Enable** and save.

It can be combined with [result channels](./threads.md) and the [automatic deletion of results](./threads.md#result-threads--channel).
