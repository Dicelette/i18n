---
title: Dice behaviour
sidebar_position: 2
---

The **Dice behaviour** section of the **Rolls** tab gathers the settings that change how rolls are computed on the whole server.

## Custom formula

A [Mathjs](https://mathjs.org/) formula applied to every roll of the server, where `[expr]` replaces `$`. See [Custom formula](./custom_formula.md).

## Disable the comparison

When this option is checked, the bot no longer shows a verdict (success, failure, critical): a comparison sign is left to the dice library, which **counts** the dice passing it (*target success/failure*). This avoids wrapping the dice in braces to count successes.

:::roll[`5d10>=8` ⟶ `[3, 9✓, 8✓, 1, 10✓]` = `[3]`]
:::

:::warning
This option also disables [opposition rolls](../introduction/expression.mdx#opposition-comparison) and [karma](./karma.md) counting.
:::

[More about comparisons](../introduction/expression.mdx#comparators).

## Pity threshold

After a number of consecutive failures, the bot guarantees an automatic success on the next roll. The field sets this number (minimum 2); leave it empty to disable pity.

The closer you get to the threshold, the higher the chance of triggering, starting at 75% of the threshold. Once the threshold is reached, pity always triggers.

:::tip
"Pity" is actually a re-roll of the dice (up to 100 times) until a success. It only applies to rolls with a comparison (`1d20+3>=15`).
:::

:::warning
To prevent cheating, "trivial" comparisons (always won or always lost, like `1d20>100`) are cached with a timestamp, to spot deliberate consecutive failures. A trivial comparison may still be counted if the message isn't detected in time (one minute). Avoid abusing trivial comparisons, and keep the threshold high enough.
:::
