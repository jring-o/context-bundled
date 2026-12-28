# Context Bundled

An arcade of video games about the people who maintain open source software. Come for the fun, and leave knowing a little more about the people behind the things you use every day.

There are no games yet. The first ones come from contributors, and one of them can be yours.

## Bring a game

You need Git and a coding agent, such as Claude Code or Codex.

1. Clone this repository and open its folder in your agent.
2. Type `/start-contribution` and what you want to make, for example `/start-contribution I want to add a game to this arcade`. In Codex, type `$` in place of `/`. The agent reads what the project has agreed and builds the game with you.
3. When you are done, type `/closeout`. It writes down what you decided and learned, and opens a pull request.

Every game here is built by an AI agent and guided by a person's judgment. Code written without an agent is not accepted.

An agent reviews every game, decides whether it fits, and tells you why. No person reviews it. People audit the arcade from time to time.

## How it works

Each accepted game teaches the next agent.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 420, "rankSpacing": 38, "nodeSpacing": 40}}}%%
flowchart TD
    accTitle: How a game gets into the arcade
    accDescr: The knowledge base gives a project context bundle to the contributor's agent. The agent builds the game while a person guides it. The game comes in with a session context bundle. An agent reviews it. What an accepted game taught goes back into the knowledge base, and a game that does not fit goes back with the reason.
    setup(["/setup-knowledge-base, once"]) --> kb
    kb[("<b>Knowledge base</b><br/>what the project has decided, and why")]
    kb -- "/start-contribution" --> pcb["<b>Project context bundle</b><br/>what matters for this one game"]
    pcb --> game["<b>The game</b><br/>an agent builds it, a person guides it"]
    game -- "/closeout" --> scb["<b>Session context bundle</b><br/>what was decided and learned, sent in with the game"]
    scb -- "/review-contribution" --> review["<b>Review</b><br/>an agent decides whether it fits"]
    review -- "accepted: /integrate" --> kb
    review -- "sent back with the reason" --> game
```

## What is here

- [The spec](SPEC.md) says what people need from the arcade.
- [The knowledge base](knowledge-base/index.md) holds the decisions, rules, and judgments of the project, and the questions that are still open.
- [The bundles](bundles/README.md) remember what happened in each contribution.
