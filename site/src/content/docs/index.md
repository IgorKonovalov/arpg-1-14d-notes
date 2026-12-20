---
title: "Overview"
sidebar:
  order: 1
---

This site describes how Diablo II: Lord of Destruction, version 1.14d for the PC, works inside: how it builds its
levels, which monsters it places in them, how it decides what an item drop is, and how the running game moves,
fights and saves. It is written for people who want to understand the game closely enough to rebuild its logic,
with the same random draws in the same order and the same arithmetic.

It is an unofficial preservation project. It holds no game files, art, text dumps or code: every page describes
behaviour in our own words. See [About](about/).

## What is here

The site holds two layers of documentation, plus a glossary and a quirks catalogue: plain-prose topic pages with small
worked numbers, tables, diagrams and interactive illustrations, and detailed subsystem specifications with step-by-step
rules and pseudocode. Each page says in words how sure we are of what it states;
[How to read the tags](reading-the-tags/) explains the wording.

This site is a simplified, redacted edition of the working documentation: internal notes, binary addresses and passages
that could not be published as written are left out, and links to pages outside this site appear as plain text.
[About](about/) says what that means, and how the diagrams and animations are drawn.

## Where to start

Read [Randomness](foundations/randomness/) first: nearly every other page depends on it. Then follow the groups in
order, or jump to the topic you need. The [Glossary](reference/glossary/) explains the terms.

### Foundations

- [Randomness: one seed per thing](foundations/randomness/)
- [Game data, tables, strings and formulas](foundations/game-data/)

### Building the world

- [How a level is built](world/levels/)
- [Monsters](world/monsters/)
- [Objects: shrines, chests, barrels and the rest](world/objects/)

### Items

- [How an item drops](items/items/)
- [Items that do not come from a monster drop](items/items-other-paths/)
- [Prices, repair, gold and wear](items/economy/)
- [Using items, and the inventory](items/inventory/)

### Characters and combat

- [Characters and hirelings](characters/characters/)
- [Combat](characters/combat/)
- [Stats and states](characters/stats-and-states/)
- [Skills and missiles](characters/skills/)
- [Saves: what a `.d2s` file holds](characters/saves/)

### The running game

- [Quests and travel: how a character moves through the acts](running/quests/)
- [Seed to world: how a game is built](running/seed-to-world/)
- [Animation and timing](running/animation/)
- [Pathing](running/pathing/)
- [Monster AI](running/monster-ai/)
- [The server frame](running/server-frame/)
- [In-game messages: how client and server talk](running/messages/)

### Client and media

- [Client visuals: sprites, overlays, effects and world rendering](client/visuals/)
- [Client audio: sound engine, spatial mixer, music and NPC speech](client/audio/)
- [Client interface: tooltips, automap, UI panels and movement prediction](client/interface/)

### Reference

- [Quirks: the traps a faithful rebuild must keep](reference/quirks/)
- [Glossary](reference/glossary/)
