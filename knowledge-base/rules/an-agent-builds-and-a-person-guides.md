---
type: Rule
title: An agent builds, and a person guides
description: The project accepts only code that an AI agent wrote and that a person's judgment guided.
status: agreed
decided_by: maintainers
accepted: 2026-12-28
needs: [F7]
sources:
  - decided by a maintainer, 2026-12-28
---

# An agent builds, and a person guides

The project accepts only code that an AI agent wrote and that a person's judgment guided. Code that somebody wrote without an agent is turned down. So is a contribution that no person guided.

**How to check it.** Look for the bundles that `/start-contribution` and `/closeout` leave with a contribution. The session context bundle says which decisions a person made. When there are none, ask how the code was made.

**Need.** [`F7`](../../SPEC.md)
