---
title: Import & Export
sidebar_position: 4
---
## Import and Export Data

Characters can be imported and exported as CSV, from the [dashboard](../config/index.md) (**Characters › Server** tab) or with the `/import` and `/export` commands.

:::tip About Dice
It is entirely possible to import specific dice for the command [`/macro`](../usage/model/dice.mdx#macro-macro), but you need to fill in the `dice` column as follows:
```md
- [dice]: [value]
```
For example:
```md
'- Athletics: 1d20+Strength
- Stealth: 1d20+Dexterity
```
:::

:::important About Excel
- Excel does not handle cells starting with `-` well and may interpret them as formulas. If this happens, you need to add `'` before the `-`.
- Excel may have issues reading and exporting text with accents. It is recommended to save the file in UTF-8-BOM format, using tools like Notepad++ or VSCode.
- Player `id`s may be recognized as numbers and altered. It is advised to save them as text by adding `'` before the `id`, like `'123456789012345678`.

It is highly recommended to disable Excel's automatic conversions:
![Excel](../assets/csv/disable.png)

And to disable the error checking rule "Numbers formatted as text or preceded by an apostrophe" in the error checking options (Formulas > Error Checking Rules):
![](../assets/csv/disable_nb.png)
:::

![Example](/assets/csv/example.png)


### Import

#### From the dashboard

In the **Characters › Server** tab, the **Import Characters** button opens a window where you can pick a CSV file or paste its content. The columns expected for your template are listed (**Format**).

The **Delete old message** option deletes the message of an already saved character before importing it again, to avoid duplicates.

The number of imported characters and failures is shown at the end, and the import is noted in the [logs channel](../config/logs.md).

#### With the command

:::usage
**`/import [csv] (delete)`**
- `csv`: The CSV file to import. It must be in UTF-8-BOM format.
- `delete`: If a character already exists, this option allows you to delete the old character message before importing. If this option is omitted, the data will be overwritten without deleting the old message.
:::

The `/import` command imports data from a CSV file.

:::tip
The [template generator form](./form.mdx) has a **Download CSV** button giving an empty file with the right columns.
:::

:::important
- Imported data will overwrite existing data, but won't delete characters that are not in the CSV file. 
- The minimum, maximum, and total points are not verified (to allow the import of characters who have gained experience or differ from others, such as monsters).
- Combinations should not be entered as is but should be directly calculated. For example, if the HP column is a combination of `Constitution` and `Endurance`, you must enter the result of these columns directly. There is no issue using formulas in a CSV, as the file export will only include the result!
:::

The following columns are necessary for the import:
- `user`: The Discord ID of the player or their username (without the `@`).
- `charName`: Depending on your template, this might be required. It is the character's name.
- `isPrivate`: `true` or `false` to specify if the sheet is private or not. If your template does not use private sheets, you can leave this column empty.
- The following columns must be the statistics of your template.

These columns are optional:
- `avatar` : The link to the character's avatar. If you don't use an avatar, you can leave this column empty. The avatar used in the display will be the player's.
- `channel` : Allows you to set a channel (also supporting thread and forum[^1]) to send the sheet to, rather than using the default channels set when registering the template.
- `dice` : Specific dice for the `/macro` command. If you don't use this command, you can leave this column empty (or delete it).


### Export Data

In the **Characters › Server** tab of the dashboard, the **Export characters** button downloads every character of the server as CSV. The `/export` command does the same:

:::usage
**`/export (private_sheet_only)`**
- `private_sheet_only`:
  - If `false`, it will include **only** characters whose sheets are **public**.
  - If `true`, it will include **only** characters whose sheets are **private**.
  - If omitted, it will include **all** characters, regardless of the sheet status.
:::

This command allows you to export the list of characters and statistics into a CSV file. 

The exported CSV file uses a semicolon as the separator.

[^1]: It is possible to use a forum, which will automatically create a post for the character. The player (and administrators) will be mentioned in the post. 
