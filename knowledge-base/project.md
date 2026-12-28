---
type: Project
title: Context Bundled
description: What Context Bundled is for, and how contributions are handled.
sources:
  - ../SPEC.md
---

# Context Bundled

## What it is for

Context Bundled is an arcade of video games about the people who maintain open source software. People come for fun, and they leave with more understanding of maintainers and more empathy for their lives. The arcade holds together as long as everything in it fits the needs of the project. A game that goes against those needs is turned down, even when it works and is fun.

**Needs:** the [spec](../SPEC.md)

## How contributions are handled

- **Maintainers:** the people who can merge into the accepted branch
- **Accepted branch:** `main`
- **Checks:** none yet, because the project has no code
- **To try it:** there is nothing to play yet. Contributors [bring the first games](decisions/the-arcade-starts-without-games.md).
- **Rules for contributors:** the [rules](rules/index.md), the [judgments](judgments/index.md), and the [practices](practices/index.md). An AI agent builds every game, and a person's judgment guides it ([the rule](rules/an-agent-builds-and-a-person-guides.md)).
- **Major changes:** they go to the governance of the project (`F9`). There is no page on governance yet, so the maintainers decide until there is one. Smaller changes come about through [accepted contributions](decisions/judgment-grows-with-accepted-work.md).
- **Bundles:** `bundles/<date>-<task>/`
- **To contribute:** run `/start-contribution`, work on a branch, and end with `/closeout`. Changes come in as pull requests on GitHub.
- **To review a contribution:** `/review-contribution`. An agent does the whole review. After an acceptance, `/integrate` runs by itself and updates this knowledge base.
- **After an acceptance:** the agent that reviewed the contribution merges it into `main` and pushes `main`, once the knowledge base is updated. No other approval is needed.
