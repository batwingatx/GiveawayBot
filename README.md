# GiveawayBot (Batwing fork)

This is the BatwingATX fork of [jagrosh/GiveawayBot](https://github.com/jagrosh/GiveawayBot), a Discord bot that runs giveaways with slash commands and an entry button. It is licensed under the Apache License 2.0 (see `LICENSE`). The original code and its credit belong to the upstream authors.

## Status

- Kept as a starting point for an automated way to give visitors gifts. The idea is the owner's, from 2026-12-21, and is based on something he saw elsewhere.
- Not deployed, run or used by Batwing yet.
- The code is unchanged from upstream commit `3c49dcf` (2024-07-05). Batwing changes so far are documentation and repository hygiene only; see `CHANGELOG.md`.

## Upstream details

The original README, with the command list, is kept in `docs/UPSTREAM-README.md`. The invite link, donation link and support server in it belong to the upstream bot, not to this fork.

## Build notes

From `pom.xml`:

- Maven project, artifact `GiveawayBot` version 4.0. The main class is `com.jagrosh.giveawaybot.Main`, which loads its settings with Typesafe Config.
- Depends on JDA 5.0.0-alpha.9, ObjectDB 2.8.7 and DiscordInteractions `master-SNAPSHOT`. The last one is an unpinned snapshot, so a build may not be reproducible.
- Batwing has not built or tested it yet.

## Versioning

Changes are made by pull request. Releases, if there are any, are git tags with entries in `CHANGELOG.md`.
