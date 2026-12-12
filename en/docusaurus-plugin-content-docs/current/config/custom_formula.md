---
title: Custom formula
sidebar_position: 7
---

This command allows you to create a custom [Mathjs](https://mathjs.org/) formula, which serves as a "template". This template will automatically replace the values between brackets `[]`.

Custom formulas are set on the [dashboard](./index.md), at two levels:
- By an administrator, for the whole server: **Rolls** tab, **Dice behaviour** section.
- By each player, for themselves: **Personal** tab of a server, or the [My account](./user%20settings/account.md) page for a default everywhere.

:::info
The server formula takes priority over the player's one.
:::

## Syntax

The custom formula must be a valid Mathjs formula. To symbolize the replacement of a value, you must use the `$` symbol as for the dice types.

Once the formula is created, the value that will be "replaced" in the `$` must be between brackets `[]`. For example, if the formula is `$ + 2`, then the rolled die must be written as `1d6 + [2]`.

:::example
- <u>Custom formula</u>: `$ + 2`
- <u>Rolled die</u>: `1d6 + [2]`
- <u>Result</u>: If the die rolls `4`, then the final result will be `4 + 2 = 6`.
:::

:::example[More complex]
- <u>Custom formula</u>: `$>85?85{cs:>=5+($-85)}:$`
- <u>Rolled die</u>: `1d100>=[$dexterity+$strength+$brawling]`
- <u>Result</u>: `1d100>={{$dexterity+$strength+$brawling>85?85{cs:>=5+($-85)}:$dexterity+$strength+$brawling}}` (*yes, this is a valid formula*)
:::

The dice can be used both in the custom formula and in the rolled die. For example, if the formula is `$ + 2d6`, then the rolled die must be written as `1d6 + [2]`. The final result will therefore be the sum of the rolled die and two six-sided dice.

## Configuration

Type the formula in the **Custom formula** field, then save. The field is checked while typing: a formula invalid for Mathjs is flagged and can't be saved. Clear the field to remove the formula.
