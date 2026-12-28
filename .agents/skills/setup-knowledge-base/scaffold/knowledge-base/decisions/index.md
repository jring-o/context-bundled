# Decisions

What the project has chosen, why, and what it turned down for it. A page belongs here when the project had a choice and settled it. With it, nobody has to argue the same choice again without a new reason.

## The form of a page

The file name is the title in small letters, with hyphens. Add the page to the list in [the index of the knowledge base](../index.md). Leave out a part when there is nothing to say. When nobody has given a reason, write "Nobody has said why."

```markdown
---
type: Decision
title: <short title>
description: <the one line that a later agent reads first>
decided_by: maintainers | contributor
accepted: <date>
needs: <the needs that it serves, by the names in the needs spec. Leave this out when there is no spec.>
sources:
  - <where it was decided or learned, such as "confirmed by a maintainer during setup, <date>", a bundle, an issue, or a page of the project>
---

# <title>

<What was decided.>

**Why.** <The reason.>

**What was turned down.** <Each other way, with the reason against it.>

**What would change it.** <Only when a maintainer said so.>

**What it leaves open.** <What is still undecided.>
```
