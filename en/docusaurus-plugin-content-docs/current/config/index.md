---
title: The dashboard
sidebar_position: 1
---

Since v6, **the whole bot configuration is done on the [Dashboard](https://dashboard.dicelette.app/)**. The old settings commands (`/admin …`, `/settings …`, `/template …` and `/csv`) were removed: only two `/admin` subcommands remain.

## Remaining commands

:::usage
**`/admin dashboard`**
:::
Gives the direct link to the server's page on the dashboard.

:::usage
**`/admin edit_me (nick) (bio) (avatar) (banner)`**
- `(nick)`: New nickname of the bot on the server.
- `(bio)`: New bio of the bot.
- `(avatar)`: New avatar image, as a file.
- `(banner)`: New banner image, as a file.
:::

Sets a custom profile for the bot on the server. When a value is not provided, the matching field is reset to its default.

Both commands are restricted by default to members with the <mark>Manage Roles</mark> permission.

:::tip
The `/import`, `/export` and `/delete_char` commands still exist: see [Import & Export](../sheet/import_export.md) and [Deletion](../sheet/edits/deletion.md).
:::

## Signing in

1. Go to [dashboard.dicelette.app](https://dashboard.dicelette.app/) and click **Sign in with Discord**.
2. The **Your servers** page lists the servers where Dicelette is present. You can add favorites, search for a server, or add the bot to a server you administer.
3. Click a server to open its configuration.

:::info
The server list is cached for 15 minutes. The **Refresh** button forces an update (after adding the bot, for example).
:::

## Navigation

A server page is split into three groups, in the left menu (or the ☰ menu on mobile):

| Group | Tab | Content | Access |
|---|---|---|---|
| Configuration | **Server** | Language, logs, access restriction, OOC deletion | Admin |
| | **Rolls** | Dice behaviour, result channels, [roll display](./display.md), hidden rolls, result link | Admin |
| | **Model** | [Sheet template](../sheet/model/ref.md), sheet channels, automatic roles, self-registration | Admin (read-only for players) |
| | **Personal** | Your [personal settings](./user%20settings/index.md) on this server | Everyone |
| Characters | **Server** | Every sheet of the server, CSV import/export | Admin |
| | **Sheets** | Your own characters | Players with a sheet |
| Karma | **Leaderboard** / **Bilan** | Luck statistics of the server and your own ([Karma](./karma.md)) | Everyone |

A player without admin rights only sees the tabs that concern them.

Changes are only applied when clicking **Save**, in the bar that appears at the bottom of the screen as soon as a field is changed. **Reset** discards unsaved changes. While changes are unsaved, you can't switch tabs.

## Server tab

![Server tab](/assets/v6/en/dashboard-serveur.png)

### Dashboard access restriction

By default, members with the <mark>Manage Server</mark> permission can administer the server from the dashboard. The **Authorized roles** field limits this access to members having one of the selected roles.

:::warning
When this option is active, members with "Manage Server" lose access by default: remember to give them one of the selected roles. Server administrators always have access, and are the only ones able to change this setting.
:::

### Language & General

- **Language**: language of the bot on the whole server, overriding the Discord client language (French or English).
- **Logs channel**: see [Logs](./logs.md).

### OOC message deletion

See [OOC message deletion](./strip_ooc.md).
