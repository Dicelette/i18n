---
title: Playground
sidebar_position: 7
---

The **playground** ([playground.dicelette.app](https://playground.dicelette.app)) lets you roll any dice and see exactly how the bot would show the result on Discord, without signing in or a server. It is the place to try a notation, a custom critical or a [display template](../config/display.md) before using it.

![Playground](/assets/v6/en/playground.png)

## Rolling

- Type a **dice expression** then click **Roll** (or press Enter). The whole bot [notation](./expression.mdx) is supported: comparisons, oppositions, `{cs:…}`/`{cf:…}` criticals, comments, shared rolls, bulk rolls, [v6 modifiers](./notation.mdx)…
- The **d4** to **d100** buttons roll a common die right away.
- The **Examples** menu fills the expression with a typical case: simple roll, comparison, opposition, keep highest, shared rolls, bulk rolls, custom criticals, comment.

## Result

- **Preview**: the message as it will look on Discord (mentions, markdown, dice symbols).
- **Markdown**: the raw text sent by the bot. The copy button puts it in the clipboard.
- Under the message: the **total**, and the theoretical **minimum**, **maximum** and **average** of the expression.

The **history** keeps your last rolls: click a line to reuse the expression, or ↻ to roll it again. **Clear** empties the history.

## Configuration

The **configuration** panel, on the left, mirrors a server's settings. The **Hide configuration** button folds it to give the result all the room, and **Reset** resets every option.

Collapsible sections:
- **General**: [custom formula](../config/custom_formula.md) and [disabling the comparison](../config/dice_behaviour.md#disable-the-comparison).
- **Character**: player pseudo, character name and statistic name, to see the message header.
- **Criticals**: critical success and failure thresholds of the template, optionally on the natural die only.

The following sections open as a sub-page (**Back to configuration** goes back to the menu):
- **Statistics**: define statistics (name and value), then use them in your dice with `$name` (for example `1d20+$strength`).
- **Custom criticals**: name, sign and formula, as in the [template](../sheet/model/critics.md#custom).
- **Display**: every option of the [roll display](../config/display.md), simple mode or advanced template.
- **Dice symbols**: the [symbol](../config/display.md#dice-symbols) of each effect.
- **Links and logs**: timestamp, link to the context and link to the saved dice.

![Display sub-page](/assets/v6/sous-page-affichage.png)

:::note
The playground configuration isn't saved: it is lost when leaving the page. To apply it to a server, copy the same settings into the [dashboard](../config/index.md).
:::

## On mobile

On a small screen, the configuration is hidden: the floating **Configuration** button, bottom right, opens the panel on the side.

![Configuration button on mobile](/assets/v6/en/playground-mobile.png)
