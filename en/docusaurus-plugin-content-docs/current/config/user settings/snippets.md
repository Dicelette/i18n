---
title: Snippets
sidebar_position: 2
---
==Snippets== are reusable dice tied neither to a character nor to a template. They make frequent rolls simpler, without any template setup.

:::important
Statistics aren't supported in snippets, as they aren't tied to a character. [Attributes](attributes.md) are, as long as they are saved.
:::

## Managing snippets

Snippets are managed in the **Snippets** section of the **Personal** tab of the [dashboard](../index.md):
- **Add**: type a **Name** and a **Dice** (for example `1d20+5`), then click **+**. If the name already exists, the dice is updated.
- **Edit** or **Delete**: directly in the list.
- **Export**: downloads your snippets as JSON, to back them up or share them.
- **Import**: imports a JSON file. Data is **merged** with the existing one: a snippet with the same name is replaced by the file's one.

Each dice is checked: an invalid snippet is flagged and isn't saved.

Don't forget to **Save** once you're done.

## Usage

A snippet is rolled with the [`/snippets`](../../usage/model/dice.mdx#snippets-snippets) command.
