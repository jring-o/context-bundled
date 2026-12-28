# Practices

How something is done here. A page belongs here when every contribution of the same kind faces the same choice again, such as where the files of a game in one language go.

Each page says which way stands. The first accepted choice stands for its kind of work. A later contribution that does it another way is weighed against it. When its way is no better, it goes back with the reason. When its way is better, that way stands from then on, and earlier contributions are brought in line. Another kind of work, such as another language, gets pages of its own. Languages and platforms are not weighed against each other. One page lists those that the project has, with the reason for each.

## The form of a page

The file name is the title in small letters, with hyphens. Add the page to the list in [the index of the knowledge base](../index.md). Leave out a part when there is nothing to say. When nobody has given a reason, write "Nobody has said why."

```markdown
---
type: Practice
title: <what the practice is about, such as "Files of a Python game">
description: <the way that stands, and for which kind of work>
decided_by: maintainers | contributor
accepted: <date>
needs: <the needs that it serves, by the names in the needs spec. Leave this out when there is no spec.>
sources:
  - <where it was decided or learned, such as "confirmed by a maintainer during setup, <date>", a bundle, an issue, or a page of the project>
---

# <title>

<The way that stands, in a sentence or two.>

**What it covers.** <The kind of work, such as games in one language. Then where its reason ends.>

**Why.** <The reason. When this way replaced another one, why it is better.>

**Other ways.** <Each way that was replaced or sent back: what spoke for it, and why it does not stand.>

**Who chose what.** <Every contribution that faced this choice, also one that was sent back. Name nobody.>

| Contribution | Way | Chosen by | Reason | What came of it |
|---|---|---|---|---|
| <date, with a link> | <its own choice, in a few words> | <a person, an agent, or "followed"> | <in a few words, or "none given"> | <stood from the start, replaced on a date, replaced another way, sent back, or in line> |

**Where the choices lean.** <For each way, how many contributions chose it for themselves, and how many of those were a person's choice. Leave out those that only followed.>
```
