---
title: Roll display
sidebar_position: 3
---

The **Roll display** section of the **Rolls** tab of the dashboard sets the shape of the result messages sent by the bot. A **preview** on the right shows live how a roll with a comparison and a plain roll will look; the **Reroll** button draws new dice.

Two modes are available:
- **Simple**: toggles and dropdowns for the common cases.
- **Advanced (template)**: a free message template, written with `{{…}}` variables.

The **Verdict**, **Dice** and **Logs** options apply in both modes.

:::info
The display is the server's one for everyone: there is no per-player display on a server with the bot. Your own display only applies elsewhere, see [My account](./user%20settings/account.md).
:::

## Simple mode

![Simple mode](/assets/v6/en/affichage-simple.png)

### Roll header

- **Displayed name**: what identifies the roller.
  - <u>Character and mention</u> (default): `Aria (@Player)`. Without a character, only the mention is shown.
  - <u>Character only</u>: the character name (the mention is used when there is none).
  - <u>Mention only</u>: `@Player`.
- **Comment position**: <u>On its own line</u> (under the player, default) or <u>Next to the player</u>.
- **Hide the comparison next to the player**: removes the `(⩾ 10)` reminder from the header.
- **Hide the player mention**: removes the mention when the bot replies directly to the roller (slash command, or kept message). This avoids a useless notification.

### Roll line

- **Hide the notation**: removes the rolled dice (`1d20+3`).
- **Hide the dice details**: removes the obtained dice (`[14]+3`).

With both options on, the line only holds the verdict and the total.

## Shared options

### Verdict

- **Disable success/fail comparison**: see [Dice behaviour](./dice_behaviour.md#disable-the-comparison).
- **Success**, **Failure**, **Critical success**, **Critical failure**: replace the words shown for the verdict. Leave empty to keep the default text, translated in the server language.

:::tip
[Karma](./karma.md) recognizes your custom words: successes and failures are still counted.
:::

### Dice

- **Sort results order**: sorts the dice of each pool by default (`4d6` → `[1, 3, 4, 6]`). Choose between <u>None</u> (default), <u>Ascending</u> and <u>Descending</u>. A sort written in the dice ([`s`, `sa`, `sd`](https://dice-roller.github.io/documentation/guide/notation/modifiers.html#sorting)) takes priority.
- **Dice symbols**: see [below](#dice-symbols).

### Logs

- **Show timestamp in logs**: adds the date and time of the roll (in the reader's time zone) to the copy of the result (result thread or channel). In the advanced template, it is the `{{time}}` variable.

## Dice symbols

The dice details flag the effect of modifiers with a symbol next to the die: `[6!, 3]` for an explosion, `[20▲]` for a critical success, etc.

![Dice symbols](/assets/v6/en/symboles-des.png)

Each symbol can be replaced by any text or emoji. An empty field keeps the default symbol, and the 👁 icon **hides** it completely. The number in parentheses tells how many symbols are changed.

| Effect | Default symbol | Example |
|---|---|---|
| Exploded | `!` | `2d6!` |
| Compounded | `!` | `2d6!!` |
| Penetrating | `p` | `2d6!p` |
| Batch explosion | `!m` | `2d6!m` |
| Batch explosion failure | `mf` | `2d6!m>=5f<=2` |
| Critical success | `▲` | `1d20cs` |
| Critical failure | `▼` | `1d20cf` |
| Success (target) | `✓` | `{5d10>=8}` |
| Failure (target) | `✗` | `4d6>4f<3` |
| Dropped | <s>struck</s> | `4d6kh3` |
| Capped (max) | `v` | `4d6max3` |
| Floored (min) | `^` | `4d6min3` |
| Re-rolled | `r` | `2d6r<3` |
| Re-rolled once | `ro` | `2d6ro<3` |
| Unique | `u` | `3d10u` |
| Unique once | `uo` | `3d10uo` |

:::note
Dropped dice (`kh`, `dl`…) are always struck through: the symbol is only added to them. A symbol is at most 8 characters long and can't contain a backtick (`` ` ``).
:::

## Advanced mode (template)

![Advanced mode](/assets/v6/en/affichage-avance.png)

The advanced mode replaces the header and line options with **a single template** describing the whole message. Values are **raw**: write the markdown around them yourself (`**bold**`, `*italic*`, `` `code` ``, `> quote`, `-# small text`…).

When switching to advanced mode, the field is prefilled with a template matching your simple options. The **Reset** button brings it back to that state. Going back to simple mode keeps the template for later.

The default template:

```md
{{name}} (`{{compare}}`) • {{time}}
 [__{{stat}}__] *{{comment}}*
  **{{verdict}}** — `{{notation}}` ⟶ `{{details}}` = `{{total}}`
```

### Variables

The **?** button of the field opens the list of variables.

![Variables help](/assets/v6/en/aide-variables.png)

**Message** (once):

| Variable | Content | Example |
|---|---|---|
| `{{name}}` | The character and the mention, as the bot shows them | **<u>Aria</u>** (*@Player*) |
| `{{character}}` | The character name, if any | `Aria` |
| `{{player}}` | The player mention | `@Player` |
| `{{compare}}` | The roll comparison | `⩾ 10` |
| `{{time}}` | The date and time, when timestamps are enabled | `12/07/2026 08:57` |
| `{{stat}}` | The statistic used | `Strength` |
| `{{comment}}` | The roll comment | `Attack` |

**Roll lines** (repeated for each result):

| Variable | Content | Example |
|---|---|---|
| `{{verdict}}` | The verdict (success, failure, critical), with your custom words | `Success` |
| `{{notation}}` | The rolled dice, with the statistics values | `1d20+3` |
| `{{details}}` | The details of the rolled dice | `[14]+3` |
| `{{dice}}` | The rolled dice alone, without modifiers | `[14]` |
| `{{total}}` | The result, with the comparison if any | `[17] ⩾ 10` |

### Rules

- **Repeated lines**: a line holding a roll variable is repeated for each result. With a [shared roll](../introduction/expression.mdx#shared-unique-rolls-reusing-results) or a [bulk roll](../introduction/expression.mdx#bulk-rolls), it appears once per result.
- **Empty variables**: when a variable has no value (no comment, no statistic, no timestamp…), the bot also removes the markdown and quotes around it, the separator before it (`—`, `•`, `|`, `:`, `#`, or an arrow such as `←`, `→`, `⟶`), or the one after it when there is none before, and the whole line if it becomes empty. No need for a "no comment" template.
- **Author required**: the template must contain `{{name}}`, `{{player}}` or `{{character}}`. The bot uses it to find who rolled (comment editing, karma).
- **At least one roll variable**: `{{verdict}}`, `{{notation}}`, `{{details}}`, `{{dice}}` or `{{total}}`.
- **Without `{{verdict}}`**, the template stays valid, but successes and failures are no longer counted in [karma](./karma.md).

The dashboard refuses to save a template breaking one of the two required rules, and shows a warning for the verdict.

:::example[A compact line]
```md
{{character}} · {{stat}}: **{{verdict}}** ({{total}}) — *{{comment}}*
```
Gives `Aria · Strength: **Success** ([17] ⩾ 10) — *Attack*`, or `Aria · Strength: **Success** ([17] ⩾ 10)` without a comment.
:::

:::example[Result as a quote]
```md
-# {{player}} • {{time}}
> **{{verdict}}** `{{total}}`
> -# {{notation}} ⟶ {{details}}
```
:::

:::tip
The [playground](../introduction/playground.md) lets you try a template on any dice before saving it.
:::

<small>For more information on the syntax of the fields: [see the dedicated page](../introduction/format.mdx).</small>
