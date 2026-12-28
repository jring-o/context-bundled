# Lessons

What contributions have taught. A page belongs here when something went differently than expected, and the next contributor could run into it too.

## The form of a page

The file name is the title in small letters, with hyphens. Add the page to the list in [the index of the knowledge base](../index.md). Leave out a part when there is nothing to say. When nobody has given a reason, write "Nobody has said why."

```markdown
---
type: Lesson
title: <short title>
description: <the one line that a later agent reads first>
found_by: <an agent | contributor | maintainers>
accepted: <date>
needs: <the needs that it serves, by the names in the needs spec. Leave this out when there is no spec.>
sources:
  - <where it was decided or learned, such as "confirmed by a maintainer during setup, <date>", a bundle, an issue, or a page of the project>
---

# <title>

**When it comes up.** <The part of the project, or what somebody notices first.>

**What happened.** <What went differently, and how that was confirmed.>

**What to do.** <What to do instead.>

**When it does not apply.** <Where it ends.>
```
