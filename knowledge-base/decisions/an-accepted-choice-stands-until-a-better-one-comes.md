---
type: Decision
title: An accepted choice stands until a better one comes
description: The first accepted way of building a kind of game stands for that kind, and later ones are weighed against it.
status: agreed
decided_by: maintainers
accepted: 2026-12-24
needs: [F6, F7, F9]
sources:
  - confirmed by a maintainer, 2026-12-24
---

# An accepted choice stands until a better one comes

The project sets no platform, no language, and no place for files in advance. Contributors choose, and they say why.

- **The first accepted choice stands** for games of the same kind, such as the file tree of games written in one language. It becomes a page in [`practices/`](../practices/index.md).
- **A later choice that differs is weighed against it.** When it is no better, the contribution goes back with the reason. When it is better, it is accepted and takes the place of the old one. Games that were built the old way then get a pull request that brings them in line.
- **Languages and platforms stand side by side.** None is weighed against another, and a new one is always welcome. It starts its own line, so what stands for games in one language does not bind games in another.
- **No choice is forgotten.** One that was replaced or sent back still counts. When later contributors keep choosing it, the project looks at the question again and can return to it.

**Why.** The arcade is meant to hold many kinds of games, on different platforms and in different languages. The best way to build each kind shows itself as people build them.

**What was turned down.** Setting one platform and one file tree for every game before the first one comes in. Leaving each choice to its own game, so that nothing stands for the next one.

**How far it goes.** It covers how games are built within one language or platform, such as where their files go. The [rules](../rules/index.md) and the needs do not change by counting contributions.

**Need.** [`F6`](../../SPEC.md), [`F7`](../../SPEC.md), [`F9`](../../SPEC.md)
