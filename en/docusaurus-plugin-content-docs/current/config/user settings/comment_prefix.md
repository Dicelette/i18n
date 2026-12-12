---
title: Comment prefix
sidebar_position: 4
---
By default, you can edit the comment of a roll by replying to the result message with a comment prefixed by `///`. Only your own rolls can be edited.

This prefix is changed in the **Edit comment prefix** field (*General* section of the **Personal** tab, or of the *Player* tab of [My account](./account.md)). Clear the field to go back to the default prefix (`///`).

Regex are supported with the following syntax: `$/regex/flags$`.

:::example[ `$/\({2}(.*)\){2}/$` which matches `((comment))` and replaces the comment with `comment` ]
:::

When using a regex, there are two cases:
- If you capture a group (`(.*)` in the example), the comment is replaced by the captured group.
- If you don't capture a group, the comment is replaced by the text matched by the regex, including the regex text. For example, with `$/\({2}.*\){2}/$`, the comment becomes `((comment))` and not `comment`.

:::info
Editing by reply only works on servers with the bot: elsewhere (direct messages, bot added to your account), Discord doesn't send it the messages.
:::
