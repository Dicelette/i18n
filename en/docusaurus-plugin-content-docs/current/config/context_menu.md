---
title: Context Menu
sidebar_position: 5
---

:::tip
To open a context menu, right-click (or long press on mobile) on a message, then select `Application`.
:::

# Create a Link to a Result

This command allows you to generate a direct link to a roll result from the bot. Useful for sharing a specific result in another channel or with another user.

The link format is customized on the [dashboard](./index.md), in the **Result link's template** section:
- Per server, by administrators: **Rolls** tab.
- Per player, for each server: **Personal** tab.

:::important
The server format takes priority over the user format.
:::

## Format

The section holds the following fields:
- **Final format**: combines the other variables to build the link.
- **Result line format** (`results`): combination of `dice`, `info` and `original dice`, joined by the separator.
- **Result separator**: text used to join several results.
- **Sub-formats**:
  - **Dice**: the raw dice result, usually `[RES](SIGN)(COMPARISON)`, for example `[29]>=10`.
  - **Info**: the information text (criticals, including custom ones, failure or success).
  - **Stat name**: the name of the statistic or macro, if any.
  - **Original dice**: the rolled dice, for example `1d100`.
  - **Character**: the name of the character who rolled.

When fields are left empty, default values are used. The **Reset** button restores the default format.

### Variables

To simplify format creation, you can use the following variables in your format fields:
- `{{dice}}` : Dice result (example: `[29]>=10`)
- `{{info}}` : Information text (example: `Critical Failure`)
- `{{name}}` : Statistic or macro name (example: `Strength`)
- `{{results}}` : List combining multiple `{{dice}}` and `{{info}}`
- `{{link}}` : Link to the message containing the dice result
- `{{original_dice}}` : The original dice rolled (example: `1d100`)
- `{{character}}` : The name of the character who rolled the dice

It is also possible to associate specific functions with these variables by adding:
- `:upper`: capitalizes all characters.
- `:lower`: lowercases all characters.
- `:title`: capitalizes the first letter of each word.
- `:capitalize`: capitalizes only the first letter.
- `:standardize`: removes accents by replacing them with standard characters (`é -> e`, `ü -> u`, etc.).
- `:trunc=N`: truncates to N characters. For example, `{{name:trunc=5}}` will give the first `5` characters of the name.
- `:short`: Keeps only the initials if the word contains several (example: `Jean-Luc Picard` becomes `JLP`).
- `:long`: Keeps the entire word unchanged (exactly as if no option were applied).
- `:sanitize_short` : Merge between `:short` and `standardize`, except that accents will only be removed for initials (example: `Émile Zola` becomes `EZ` instead of `ÉZ`). Should be used instead of `:short` and `:standardize`.

These options are applied in the order in which they are written. For example, `{{name:short:upper}}` will give the initials in uppercase.

These variables can only be used in the corresponding format fields, not in the final format.

#### Results (`{{results}}`)
The `{{results}}` variable is actually a list joined by the result separator. This variable **can only** contain:
- `{{dice}}`
- `{{info}}`
- `{{original_dice}}`

#### Final
The final format may only contain `{{results}}`, `{{link}}`, `{{name}}` and `{{character}}`.

![Variable Diagram](../assets/variable_diagram.png)

### Default

By default, the format is defined as follows:
- Final: `[[{{name}}{{results}}]](<{{link}}>)`,
- Results: ``{{info}} `{{dice}}` ``,
- Join results: `; `,
- Dice: `{{dice}}`,
- Info: `{{info}} - `,
- Name: `__{{name}}__: ` ,
- Original Dice: `{{original_dice}}`,
- Character: `{{character}}`

Which gives: ``[[__Name__ :  Critical Failure - `[29] ⩾ 10`]](<https://discord.com/channels/guildId/channelId/messageId>)``
