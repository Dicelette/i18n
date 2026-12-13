---
title: General information
sidebar_position: 1
---

## Dice Rolling

:::usage
**`/roll [dice] (comments) (critical_success) (critical_failure) (?hidden)`**
- `dice`: The dice to roll, which can be a simple die (e.g., `d20`, `2d6+3`, etc.) or a more [complex expression](./../introduction/expression.mdx).
- `comments` : Optional comments that will overwrite any comments written in the `dice` value.
- `critical_success`: Overwrite the critical success value. Need to be written with the sign (`>=,<=, ==`, etc.). Will overwrite if the critical success is defined with [the associated syntax](./../introduction/expression.mdx#cs-cf).
- `critical_failure`: Same as above, but for failure. 
- `?hidden`: Optional boolean to indicate if the roll should be hidden (cf. [hidden roll](../config/threads.md#hidden-rolls)).
:::

To understand all the dice notations that can be used with the bot (direct, indirect, semi-direct notation), see [this page](./message.md).

![Roll](/assets/rolls/slash-commands.gif)

## Creating a New Scene

:::usage
**`/scene [name] (tempo)`**
- `name`: The name of the scene, which will be used to create a thread.
- `tempo`: Create a time bubble (the thread will be prefixed by a clock and named with today's date by default)
:::

The bot will then create a new thread, prefixed with `🎲`, where it will send dice logs. This thread will be named after the `scene`, and all other threads prefixed with `🎲` will be archived.

![Scene](/assets/rolls/scene.gif)

## Karma

The bot will automatically count successful and failed rolls on the server by user. <mark>This only works for dice rolled with the bot with a comparison</mark>, indicating `Failure` or `Success` in the message. Critical are also counted.

Karma can also be browsed, with more details, on the [dashboard](../config/karma.md).

This command allows you to obtain:
- A leaderboard of the most (or least!) lucky players on the server,
- The metrics of a specific player,
- Global statistics for the server.

:::usage
**`/karma bilan (@user)`**
- `@user`: Optional, allows you to get statistics for a specific user.
:::

:::usage
**`/karma leaderboard (type)`**
- `type`: Allows you to choose the type of dice to display. Choices are `Success`, `Failures`, `Critical Success`, `Critical Failure` and `Total`.
Without a chosen type, it displays the server statistics, as well as the leaderboard for each type.
:::

:::usage
**`/karma server`**
Displays the global statistics for the server.
:::

:::usage
**`/karma reset (@user) (everyone)`**
Resets the ranking.

Options are reserved for administrators :
- `@user`: Optional, allows you to reset the statistics of a specific user.
- `everyone`: Optional, if specified, resets the statistics for all users on the server.
:::

:::warning
Karma only works for dice rolled with the bot. Custom criticals aren't counted as criticals, but [custom verdict words](../config/display.md#verdict) are recognized.
:::

## Choose
:::usage
**`/choose [list] (how_many)`**
- `list`: A list of items separated by commas, semicolon or a space.
- `how_many`: Optional, number of items to choose. Default is 1.
:::

This command allows to randomly select one or more options from a given list.

## 8ball
:::usage
**`/8ball (question) (?include_elusive)`**
- `question`: Optional, the question to ask the 8ball.
- `?include_elusive`: Optional, boolean to indicate if the answer can be elusive (e.g., "Maybe", "I don't know", etc.). Default is false.
:::

Ask question to the [magic 8ball](https://en.wikipedia.org/wiki/Magic_8_Ball) and get a random answer from the possible answers.


## Help

There are several help commands, depending on what you need:
- `/commands info`: Displays general bot info, including how to roll a die or create a scene.
- `/commands admin`: Reminds that configuration happens on the [dashboard](../config/index.md) and lists the remaining administration commands.
- `/commands register`: Displays specific help for registering a server model and character files, and directs you to [documentation](../sheet/model/index.md).
- `/commands bug`: Displays a link to create a bug report.
- `/commands suggestion`: Displays a link to make a suggestion.
- `/aide` : Bot general help (syntax, usage...)
- `/info`: Get bot general stats (number of server, version, uptime) and useful links.

<small>For more information about the commands syntax, see: [the dedicated page](../introduction/format.mdx).</small>