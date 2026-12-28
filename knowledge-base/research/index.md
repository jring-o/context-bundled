# Research

What somebody has looked up about the subject of the project, with the sources. A page belongs here when it rests on something outside the project that the next agent can open and check. What the project's own people know, without a source, belongs in [background](../background/index.md).

## The form of a page

One page answers one question. The file name is the title in small letters, with hyphens. Add the page to the list in [the index of the knowledge base](../index.md). Leave out a part when there is nothing to say. Write in your own words. A published source is named, although no contributor and no maintainer is.

```markdown
---
type: Research
title: <short title>
description: <the answer in one line, which a later agent reads first>
found_by: <an agent | contributor | maintainers>
looked_up: <the day somebody last opened the sources>
accepted: <date>
needs: <the needs that it serves, by the names in the needs spec. Leave this out when there is no spec.>
sources:
  - <each source: its name, who published it, when, and the link>
---

# <title>

**The question.** <What somebody wanted to know, and what for.>

**What was found.** <The answer, with the source behind each statement.>

**How far it holds.** <Whom or what the sources cover, how old they are, and where they disagree.>

**What is not known.** <Leave this out when there is nothing.>
```
