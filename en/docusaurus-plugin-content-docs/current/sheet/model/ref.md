---
title: "Managing the template"
description: "Create, edit and delete the character sheet template from the dashboard."
sidebar_position: 1
---

The template is managed in the **Model** tab of the [dashboard](../../config/index.md). Players without admin rights see it read-only.

:::info
The `/template register`, `/template update` and `/template delete` commands were removed in v6: everything happens on the dashboard.
:::

## Create the template

![No template](../../assets/v6/modele-vide.png)

Without a template, the tab offers a **Create a template** button. A window opens, with several tabs:

- **Channels**:
  - **Template channel** (required): text channel where the bot sends the template message, with the character registration button. The message is pinned.
  - **Default channel**: channel (text or forum[^1]) where sheets are posted.
  - **Private channel** (optional): channel for private sheets.
- **General**: required character name, total of statistics and **forced distribution** (error if the sum of statistics is below the total), dice type, critical success and failure thresholds. See [Dice and criticals](./dice.md).
- **Statistics**: name, minimum, maximum, or combination of other statistics, and exclusion from the dice type. See [Statistics](./statistics.md).
- **Macros**: skill dice, name and formula.
- **Custom criticals**: see [Critics](./critics.md).

The **Import** button fills the form from a JSON file (an exported template, or one made with the [form](../form.mdx)).

Click **Save** to save the template and send its message.

:::danger About private sheets
If a sheet isn't marked as private but is posted in a channel players normally can't access, they can still see it with <mark>`/display`</mark> and <mark>`/graph`</mark>.
:::

## Edit the template

The **Edit** button reopens the same window. In the **Channels** tab, two options are added:
- **Update all server characters**: updates the template information on every existing sheet.
- **Delete all server characters**: permanently deletes every sheet. Remember to [export](../import_export.md) them first.

The **Export** button downloads the template as JSON.

Changing the default channel doesn't move existing sheets: their channel and message are kept.

## Delete the template

The **Delete** button removes the template (and its message, if the bot can access it). Existing characters aren't affected.

## Other settings of the tab

- **Sheet channels**: default and private channels, editable without reopening the template.
- [**Automatic roles**](../../config/auto_role.md).
- [**Self-registration**](../../config/self_registration.md).

---

<small>For more information on the syntax of the fields: [see the dedicated page](../../introduction/format.mdx).</small>

[^1]: With a forum, the bot automatically creates a post for each character, where the player (and administrators) are mentioned.
