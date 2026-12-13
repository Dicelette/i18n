---
title: Karma
sidebar_position: 11
---

The bot automatically counts, per player and per server, successful, failed and critical rolls. Only rolls made with the bot **with a comparison** (and therefore a verdict) are counted.

Karma is shown in the **Karma** group of the [dashboard](./index.md), or with the [`/karma`](../usage/index.md#karma) command.

## Leaderboard

![Leaderboard](../assets/v6/karma-classement.png)

- **Server statistics**: total number of rolls and players, then the total and average per player of successes, failures, critical successes and critical failures.
- **Leaderboard** of the players:
  - **Search** a player by name.
  - **Rank by** total, successes, failures, critical successes or critical failures, as a **raw** value or a **ratio** (percentage of the player's rolls).
  - **Min. rolls**: only shows players with at least this many rolls, so a player with three lucky rolls isn't first by ratio.
  - Click a player to show their details.

## Bilan

![Bilan](../assets/v6/karma-bilan.png)

Your own karma on the server: number of rolls, successes, failures and criticals with their percentage, and your current streaks and records.

### Reset karma

The **Reset karma** section permanently erases statistics:
- a player can reset their own karma;
- an administrator can pick any player of the server.

:::danger
This action can't be undone.
:::

## Public pages

The share button of the leaderboard, of a player or of the bilan copies a public link. Public pages (`/karma/<server>/leaderboard` and `/karma/<server>/<player>`) can be viewed without signing in, and show a preview when shared on Discord.

![Public karma page](../assets/v6/karma-public.png)

## What is counted

- The verdict of the message (success, failure, critical success, critical failure), including [custom verdict words](./display.md#verdict).
- [Custom criticals](../sheet/model/critics.md#custom) aren't counted as standard criticals.
- With an [advanced display template](./display.md#advanced-mode-template) without `{{verdict}}`, or when the [comparison is disabled](./dice_behaviour.md#disable-the-comparison), nothing is counted.
