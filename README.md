# Game Design Through Playtesting

[![a11v lab](https://a11v.dev/badge.svg)](https://a11v.dev/game-design-through-playtesting)

A game design skill for coding agents. Start with a moment of play, predict what a player might try next, and check the prediction against the game and a human playtest.

## Try a design review

> A player hits a tower ten times. It collapses into a bridge, but the player has already crossed the river. Use game-design-through-playtesting to review this encounter. Keep the files unchanged.

A useful review separates the pleasure of toppling the tower from the usefulness of the bridge. It might compare one hit with ten, look for changes between hits, and trace a route that makes the bridge useful. A player who returns just to watch the tower fall gives you a reason to preserve the spectacle.

## Install

Copy [the entire skill folder](skills/game-design-through-playtesting/) into your project's `.agents/skills/` for Codex or `.claude/skills/` for Claude Code. Keep the five reference files beside the instructions in their original `references/` directory. Check for a local copy before overwriting anything. Start a fresh session and try the review above.

## Run a small experiment

> Use game-design-through-playtesting to prototype one change to this encounter. Preserve the original. Compare both paths before I play and keep the solution hidden. After I play, compare my actions with the prediction before proposing another edit.

The agent can use your existing game and test tools to replay inputs or build a small model. Agree on the scope of edits first. A replay can show that a route works. Only observing players can tell you whether they choose it. You decide which changes to keep.

## Requirements

Design reviews can start from a scene description. Implementation and automated checks require a runnable project, the relevant tools, and permission to edit or run it. This package contains Markdown instructions and references. It includes no game engine, executable code, or player telemetry.

## License

[MIT](LICENSE) © 2026 AllegroMoltoV

---

<img src="https://raw.githubusercontent.com/AllegroMoltoV/a11v-dev/main/site/assets/logo-on-light.svg#gh-light-mode-only" alt="a11v lab" width="120"><img src="https://raw.githubusercontent.com/AllegroMoltoV/a11v-dev/main/site/assets/logo-on-dark.svg#gh-dark-mode-only" alt="a11v lab" width="120">

by [a11v lab](https://a11v.dev/game-design-through-playtesting).

a11v lab のロゴは、このリポジトリのライセンスの対象外です。 / The a11v lab logo is not covered by this repository's license.
