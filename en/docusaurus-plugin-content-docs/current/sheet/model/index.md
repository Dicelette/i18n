---
title: Template
sidebar_position: 1
---

The template is created directly from the **Model** tab of the [dashboard](../../config/index.md). You can also prepare a JSON file with the [form](../form.mdx) and import it.

See the template examples in the `template` files [here](https://github.com/Dicelette/discord-dicelette/tree/main/template).

:::info Note
Statistics and dice are optional:
- <mark>`/dbroll`</mark> will only be available if you **don't** specify a die type with `$`. Otherwise, you will need to register statistics to be able to use it.
- Without dice, you won't be able to use <mark>`/macro`</mark>. 
:::

## Next steps

Once the template is ready, save it from the dashboard: see [Managing the template](./ref.md#create-the-template).

## TLDR
1. Open the **Model** tab of the [dashboard](https://dashboard.dicelette.app/) and click **Create a template** (or import a JSON made with the [form](../form.mdx)).
2. Pick the template channel and save: the bot sends the registration message there ([details](./ref.md#create-the-template)).
3. Create a player file by clicking on the "Register character" button.
4. Fill in the character information and click on "Validate".
5. Modify command access rights if necessary.

---
<small>For more information on field syntax: [see dedicated page](../../introduction/format.mdx).</small>

[^1]: It is possible to use a forum, which will automatically create a post for the character. The player (and administrators) will be mentioned in the post.