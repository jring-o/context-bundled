# Specification: Context Bundled

This document says what people need from Context Bundled and why. It names no technology, so that the same needs can be met with other means later.

## 1. Intent and needs

Context Bundled is an arcade of video games about the people who maintain open source software.

**The problem.** Most people don't know how the digital world is kept running. Apps, cars, smart fridges, and AI all depend on code far below the surface, and often a single person looks after a piece of it. Many of these maintainers work for free, beside a job, a family, and a life of their own, because they love the work and the community around it. Their work goes largely unseen, and many of them wear out under the load.

**What the arcade does about it.** People come to the arcade for fun, and they leave with more understanding of maintainers and more empathy for them. The games also show how society can support this work and make the systems that everybody depends on more resilient.

**Whom it serves.** Players are all people who want to play a video game, whether or not they know anything about software. 

## 2. Capabilities and domain rules

### `F1`: People have fun

- **What people need:** games that are worth playing for the fun alone, without any preaching.
- **Why:** people stay with a game because they enjoy it, and while they play, they learn about the world in which it is set.
- **You can see it when:** somebody who has never heard of open source plays a game and wants another round.

### `F2`: Players find out who keeps the digital world running

- **What people need:** to learn about the people behind the things they use every day.
- **Why:** most people use the results of this work without knowing that it exists.
- **You can see it when:** a player can say afterwards what a maintainer does and which everyday things would stop working without that work.

### `F3`: Players feel for the maintainer

- **What people need:** to meet the maintainer as a whole person, who has a job, a family, and a life, and who maintains software out of love for the work.
- **Rule:** the maintainer is the hero of the game. A flawed hero or an anti-hero is fine. Nobody else takes that place, whether a person or a company. The maintainer is never the villain. Others in the game may attack the maintainer, but the player never does.
- **Why:** people support the work of somebody they understand and care about.
- **You can see it when:** the player is on the maintainer's side in every game.

### `F4`: Players see how society can support maintainers

- **What people need:** to see what helps maintainers over time, and what makes digital infrastructure more resilient to security threats, natural disasters, and age.
- **Why:** maintainers get more support when people know which kinds of support make a difference.
- **You can see it when:** a player can name something that would make a maintainer's life easier or their code safer.

### `F5`: Players see the community

- **What people need:** to see the community around the code as a critical part of digital infrastructure.
- **Why:** software that people take for granted would stop working without the community around its code.
- **You can see it when:** the arcade has games in which other people around a project matter to how things turn out.

### `F6`: Players choose among very different games

- **What people need:** one place with many games in many styles, all around the same theme.
- **Why:** people enjoy different kinds of games, and what they learn about the theme adds up from one game to the next.
- **You can see it when:** two games in the arcade look and play nothing alike, and both are clearly about maintainers.

### `F7`: Anybody can bring a game

- **What people need:** to get from an idea to a submitted game by guiding an AI agent that builds it.
- **Why:** the arcade starts without games and grows through the games that its community brings.
- **You can see it when:** somebody who has never talked with the arcade's maintainers submits a game that is ready to be judged.

### `F8`: Contributors know what fits, and why

- **What people need:** to read the needs, the judgments, and the decisions of the project before they build, and to get a reason when a contribution is turned down.
- **Why:** each contribution is judged by them, so everything that can decide about a contribution has to be open to its contributor.
- **You can see it when:** each answer to a contribution names the need or the judgment that it rests on, and the contributor's agent can look it up.

### `F9`: The project's judgment grows with what it accepts

- **What people need:** to build on what earlier contributions have settled.
- **Rule:** what was learned while making an accepted contribution joins the shared knowledge of the project, without a vote. A major change goes to the governance of the project.
- **Why:** needs evolve as more people use and shape the arcade.
- **You can see it when:** a later contributor uses something that an earlier contribution taught.

## 3. How contributions are judged

The test is whether a contribution serves the needs above. Every game has to be fun (`F1`) and has to make the maintainer the hero (`F3`). Beyond that, a game can tell any part of the story, and the arcade as a whole tells all of it. These examples show how it works:

| Contribution | Judgment | Reason |
|---|---|---|
| A fun taxi game whose driver happens to be a maintainer | Turned down | The game says nothing about maintaining software. (`F2`, `F3`) |
| A taxi game whose driver also has to keep critical code going while driving | Accepted | It shows the life of a maintainer who works another job. (`F3`) |
| A game in which the player wins by wearing a maintainer down and taking over the project | Turned down | The player attacks the maintainer. (`F3`) |
| A game in which the player is the maintainer and somebody else tries to take over the project | Accepted | The maintainer is the hero and defends critical software. (`F3`) |
| A game that celebrates a large technology company | Turned down | The company is the hero, and the maintainers are missing. (`F3`) |
| A game in which a large technology company ends up supporting the maintainer, who stays the hero | Accepted | It shows how maintainers can be supported. (`F3`, `F4`) |
