# Rules

What has to hold in every contribution. A page belongs here when a contribution that breaks it is always turned down, and when a reviewer can answer yes or no. Only a maintainer sets a rule.

## The form of a page

The file name is the title in small letters, with hyphens. Add the page to the list in [the index of the knowledge base](../index.md). Leave out a part when there is nothing to say. When nobody has given a reason, write "Nobody has said why."

```markdown
---
type: Rule
title: <short title>
description: <the one line that a later agent reads first>
decided_by: maintainers
accepted: <date>
needs: <the needs that it serves, by the names in the needs spec. Leave this out when there is no spec.>
sources:
  - <where it was decided or learned, such as "confirmed by a maintainer during setup, <date>", a bundle, an issue, or a page of the project>
---

# <title>

<The rule, in a sentence or two.>

**Why.** <The reason.>

**How to check it.** <What a reviewer looks at.>

**How far it goes.** <What it does not forbid, and where it ends.>

**What it leaves open.** <What a contribution may still run into.>
```
