---
title: Attributes
sidebar_position: 3
credit: neantderthals
---

<mark>Attributes</mark> allow each user to define and manage specific numerical attributes for a server, without the need to configure a template or accompany the template.

Attributes also supports combination **only** between them, but not with statistics. This allows you to create more complex attributes based on the basic ones, without having to create a template for it.

:::example
- `force` = `12`
- `Agility` = `10`
- `force+agility` = `12+10` = `22`
:::

:::warning
If a record has statistics, the attributes are added to it, **but** the statistics replace attributes with the same name.
:::

:::tip
Attributes doesn't allow to enable and use `/dbroll`, `/macro`, `/display` and `/calc` without a configured template.
:::

## Usage

Unlike [snippets](snippets.md), attributes cannot be used directly. They function as shortcuts (similar to statistics) in the form of keys. In practical terms, this allows the **name** of an attribute to be used in a die roll, prefixed with the `$` symbol.

:::example[`1d$force`]
When `force` is `12`, the die is automatically converted to `1d12`.
:::

This syntax can be used:
- In `/roll` roll commands
- In [direct notation](../../usage/message.md)
- In roll commands linked to character sheets (`/dbroll`, `/macro`) as well as their equivalent in `/mj`.
- In `/calc` and `/math` commands (only on a server)

:::tip
As with snippets, each key must be unique. It is recommended to use:
- short names;
- without spaces (if a space is used anyway, the value remains accessible by replacing spaces with `_` or `.`).
- without `-` (hyphen) because they can be confused with negation (`$myStat-10`)
:::

:::warning
Attributes are stored globally at the server level and are therefore shared between all characters belonging to the same player.
:::

![](../../assets/attributes/usage.png)
![](../../assets/attributes/usage_2.png)
:::danger
To be used in a snippet or a macro, an attribute must first be registered.
:::

## Managing attributes

Attributes are managed in the **Attributes** section of the **Personal** tab of the [dashboard](../index.md), under **Personal attributes**:
- **Add**: type a **Name** and a **Value**, then click **+**. If the attribute already exists, its value is updated. The value can be a number or a formula combining other attributes: the computed result is shown next to it (`= 22`).
- **Edit** or **Delete**: directly in the list.
- **Export**: downloads your attributes as JSON.
- **Import**: imports a JSON file. Data is **merged**: an attribute with the same name is replaced by the file's one. Only valid attributes are imported.

:::warning
An attribute name must not contain a hyphen (`-`).
:::

Don't forget to **Save** once you're done.

## Replace unknown values

The **Replace unknown values** field replaces unknown attributes in a roll with a default value. Clear the field to disable the replacement.

You can use dice or other attributes, as long as they are known during later rolls.

:::info
The value isn't checked when saving.
:::

:::warning[This option doesn't work with:]
- `/dbroll`: when the roll is linked to a **character sheet** (especially in **expressions**).
- `/macro`: when the macro is linked to a statistic.
- `/calc`
:::
