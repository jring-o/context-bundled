# Judgments

How to tell whether something fits, with the cases that show it. A page belongs here when the answer depends on what a contribution does, and a rule alone would get some cases wrong.

## The form of a page

The file name is the title in small letters, with hyphens. Add the page to the list in [the index of the knowledge base](../index.md). Leave out a part when there is nothing to say. When nobody has given a reason, write "Nobody has said why."

```markdown
---
type: Judgment
title: <short title>
description: <the one line that a later agent reads first>
decided_by: maintainers | contributor
accepted: <date>
needs: <the needs that it serves, by the names in the needs spec. Leave this out when there is no spec.>
sources:
  - <where it was decided or learned, such as "confirmed by a maintainer during setup, <date>", a bundle, an issue, or a page of the project>
---

# <title>

<The question to ask, and how to tell.>

**Why.** <The reason.>

**Cases.**

| Contribution | Judgment | What made the difference |
|---|---|---|
| <what it did, with a link when there is one> | <accepted or turned down, with the date> | <the reason> |

**How far it goes.** <Where the limit seems to lie.>

**What it leaves open.** <A case that nobody has judged.>
```
