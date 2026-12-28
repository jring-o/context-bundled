# Background

The history of the project and of the world that it works in, as its own people know it: how it began, what came before, and what somebody new would not know. What somebody has looked up, with sources, belongs in [research](../research/index.md).

## The form of a page

The file name is the title in small letters, with hyphens. Add the page to the list in [the index of the knowledge base](../index.md). Leave out a part when there is nothing to say. When nobody has given a reason, write "Nobody has said why."

```markdown
---
type: Background
title: <short title>
description: <the one line that a later agent reads first>
found_by: <an agent | contributor | maintainers>
accepted: <date>
needs: <the needs that it serves, by the names in the needs spec. Leave this out when there is no spec.>
sources:
  - <where it was decided or learned, such as "confirmed by a maintainer during setup, <date>", a bundle, an issue, or a page of the project>
---

# <title>

<What is known.>

**Where it comes from.** <The project's people, or the page that says it. When there is research on it, link that page.>

**What is not known.** <Leave this out when there is nothing.>
```
