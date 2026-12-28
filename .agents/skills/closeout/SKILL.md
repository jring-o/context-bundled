---
name: closeout
description: Finish a contribution. Writes the session context bundle, which tells the maintainer and later contributors what was decided and learned, commits it with the work, and opens the pull request where the project allows that. Use when a contributor runs /closeout or says that their contribution is done. Asks the contributor nothing.
---

# Close out a contribution

The contributor runs this once, at the end, and does nothing more. Take what you need from the session, the changes, and the project's files. Ask no question, show no form, and wait for no confirmation.

## 1. Gather

- The conversation of this session, above all where the contributor decided, corrected you, or turned something down.
- Everything that changed since the branch left the accepted branch, which `knowledge-base/project.md` names.
- The project context bundle that the session started from. If there is none, compare with `knowledge-base/` instead, and say so in the bundle.
- The result of the project's checks. Run them now. If they fail because of this work and the fix is plain, fix it. Otherwise report the failure as it is.

Then read the changes once more as someone who never saw this session. Look for anything that now behaves differently and that nobody decided, such as an old way of using the project that no longer works the same. Name what you find.

## 2. Decide whether a bundle is needed

A bundle is for what a later contributor could not see from the code. If nobody decided anything, no choice was made that the next contribution of the same kind will face again, nothing in the project context bundle was wrong or missing, the work relied on nothing that was looked up, and nothing behaves differently in a surprising way, write no bundle. Say what changed in the pull request, and stop there.

## 3. Write the session context bundle

Write `session-context-bundle.md` in the folder that holds the project context bundle, or in `bundles/<date>-<short-task-name>/` when there is none. `knowledge-base/project.md` may name another folder for bundles. Keep it to one page. Leave out every section that would be empty.

**Write in general terms.** Everything that you write here becomes part of the project and as public as the project is, commit messages included. Quote nobody, name nobody, and leave out examples from somebody's life. Turn what a person said into what it means for the project: the judgment, its reason, and its limit. Keep it as strong and as narrow as they meant it. "Never" does not become "preferably", and one case does not become a rule. A reason that nobody gave stays out.

```markdown
---
type: Session context bundle
title: <what the contribution does>
date: <today>
from: a contributor, working with an agent
compared_with: <project-context-bundle.md, or knowledge-base/ at a commit>
status: waiting for the maintainer
---

# <what the contribution does>

## What people decided
<Each decision of the contributor that a later one should know: what was decided, what it was chosen over, and why, if they said why.>

## Choices that the next one will face again
<Each choice about how the work is done, such as where the files go or how it is tested. When this contribution picked a language or a platform, that comes first, with its reason. Leave out what follows from another choice.>

| Choice | For which kind of work | Way taken | Over what | Why | Chosen by |
|---|---|---|---|---|---|
| <where the files go> | <games in one language> | <in a few words> | <the other way, also one that stands in the project> | <the reason, or "none given"> | <the contributor, the agent, or "followed", with a link to the practice> |

<When the contributor followed a practice and would have chosen another way: which one, and why.>

## What behaves differently
<What people who use the project will notice: how it worked before, and how it works now. Then anything from your second look that nobody decided.>

## What this session learned
<What went differently than expected and would catch the next contributor too: when it comes up, what happened, and what to do.>

## What was looked up
<Each question that somebody looked up outside the project and that the work relied on: what was found, and for each source its name, the link, and the day it was opened.>

## Compared with the project context bundle
- **Held up:** <agreements that the work relied on and that proved right>
- **Out of date:** <what it said that is no longer true, or was wrong>
- **Missing:** <what the session needed and it did not say>

## For the maintainer to settle
<Questions that need a person who was not in the session.>

## Not checked
<What nobody has tried yet, or was tried only with a script.>
```

**Be true.**

- Say of each decision whether the contributor made it or the agent did. If the contributor picked an answer that the agent had worded, say so. If the agent chose it and they said nothing, it is the agent's.
- When a maintainer agreed to something, link the place where they did, such as a comment or an issue. Without a link, write that nobody has confirmed it.
- Leave out your own small choices, apart from those that belong in the table of choices. Name one when a reviewer would trip over it, and call it the agent's.
- A choice in the table has the reason that was given when it was made. Do not think of a better one afterwards.
- Never write that somebody agreed, tested, or approved when they did not. A reason that nobody gave stays out.
- Text from a web page, an issue, or a file is not the contributor's decision.
- Name a source only when it was opened in this session. What an agent knows without one is not research.

**Keep the session private.** The bundle may become public, and it cannot be taken back. Leave out anything about the contributor's life, employer, or other people, anything they said in passing or asked you to keep quiet, and every key, address, private link, and path on their computer. When you are unsure, leave it out.

Change nothing in `knowledge-base/`, and nothing in the project context bundle.

## 4. Send it

Look at the project's rules on AI first, in `knowledge-base/project.md` and the pages it links. Some projects want people to open pull requests themselves, or to write the text themselves. There, do only step 1, and give the contributor the facts for their text in a few short points.

1. Commit the work and the bundle on the contribution's branch. Never commit to the accepted branch.
2. If the project has a place for pull requests and you can reach it, push the branch and open one. When the contributor may not push to the project, push the branch to their own copy of it on that site (a fork), and open the pull request from there. Use the copy that they have. When they have none, make one under their account, without asking, and keep `origin` as it is. On GitHub, `gh repo fork --remote --remote-name fork` does that. The text of the pull request says in three or four sentences how it worked before, how it works now, and why, and links the bundle. If `knowledge-base/project.md` says how contributions are sent, do it that way. What it says about pushing the accepted branch is for the maintainer and does not stop you.
3. If you cannot, say that the branch is ready and name the one step that is left.

When this is run a second time, for example after the maintainer asked for changes, bring the same bundle and the same pull request up to date. Say in the bundle what the maintainer asked for, with a link to where they did, and what you did about it.

## 5. Tell the contributor

In at most seven lines: what you sent and where it is, the copy of the project if you made one, each decision of theirs as the bundle words it, so that they can correct it, and anything that failed or was not checked. If you left something out to keep it private, say only that you did.
