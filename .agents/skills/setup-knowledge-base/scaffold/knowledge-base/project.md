---
type: Project
title: {{name}}
description: What {{name}} is for, and how contributions are handled.
sources:
  - {{"confirmed by a maintainer during setup", with the date}}
  - {{the project's own pages that you used}}
---

# {{name}}

## What it is for

{{The point of the project and what would ruin it, in a few sentences. Then what the project's own pages add, with links.}}

**Needs:** {{a link to the project's needs spec. Leave this out when it has none.}}

## How contributions are handled

- **Maintainers:** {{a link to the project's own list, or "the people who can merge into the accepted branch"}}
- **Accepted branch:** {{name}}
- **Checks:** {{the command that you ran}}
- **To try it:** {{how a person sees a change working}}
- **Rules for contributors:** the [knowledge base](index.md), {{links to the contributing guide, and to any rule on AI}}
- **Major changes:** {{how the project settles a change to what it is for, with a link to its governance. Without one, the maintainers decide.}} Smaller changes come about through accepted contributions.
- **Bundles:** `bundles/<date>-<task>/`{{, or another folder if that name is taken}}
- **To contribute:** run `/start-contribution`, work on a branch, and end with `/closeout`. {{How this project takes changes, such as a pull request or a mailing list. If its rules on AI leave a step to people, such as opening the pull request or writing its text, say here that the contributor does that step.}}
- **To review a contribution:** a maintainer runs `/review-contribution`. After an acceptance, `/integrate` runs by itself and updates this knowledge base.
- **After an acceptance:** {{how the project merges, how many approvals it needs, and whether to push the accepted branch or leave that to the maintainer}}
