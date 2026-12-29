# Learn software design by building a football game

Dec 29, 2026 · @Furkan

Build a footballer career game in small playable versions, and learn each design concept when the code first needs it. A football game is mostly a simulation engine, so the queue simulator from my MSc thesis is a head start. Realistic matches and ratings are largely a statistics problem.

## Language

**Start with Python and no graphics.** It improves the code I write at work and keeps the focus on design rather than syntax.

Once the text game is fun, port the engine to **C# and Unity**. C# will feel familiar after Java, and porting shows whether the design was clean. The cost is some rewriting. Skip C++.

## The path

| Version | What is playable | What it forces me to learn |
| --- | --- | --- |
| 0.1 | Simulate one match | Functions, dataclasses, git, tests |
| 0.2 | A full league season | Classes, composition, iterators and generators |
| 0.3 | I am a player: attributes, training, ratings | Enums, properties, separating logic from display |
| 0.4 | Key match moments with choices: shoot, pass, dribble | Polymorphism, Strategy and State patterns |
| 0.5 | Life: money, relationships, morale, media | Events, the Observer pattern, decoupling |
| 0.6 | Transfers, contracts, multi-season careers, saves | Persistence, architecture, refactoring |
| 1.0 | Unity version | C#, UI, game loop |

Keep team data in separate files with fictional names. Real clubs and players raise licensing issues if the game is published.

## Rules against getting stuck

1. **Problem first, theory second.** Study a concept only when the code hurts without it, for 20 minutes at most.
2. **Work small.** Three 45-minute sessions a week, each ending with something that runs.
3. **Ugly is allowed.** Each version ends with one refactoring session, so perfectionism has its own slot.
4. **I write the core; Claude reviews.** Use AI freely for data, UI and boilerplate, but only keep code I can explain.

This project replaces the exercises in my Advanced Python phase, with *Fluent Python* as a lookup book. Two parallel plans would compete for the same evenings.

## Session 1: simulate one match

- [ ] Create a git repo and one file, `match.py`.
- [ ] Write a `Team` dataclass with `name`, `attack` and `defense` (0–100).
- [ ] Write `expected_goals(attacker, defender)`. Try `1.35 * exp((attack - defense) / 40)`, using the attacker’s attack and the defender’s defense.
- [ ] Write `simulate_match(home, away, rng)`, drawing each side’s goals from a Poisson distribution. Pass in the random generator so results are reproducible.
- [ ] Simulate 10,000 matches between a strong and a weak team, then print the win, draw and loss percentages.

**Done when** the percentages look believable to a football fan. No players, home advantage or league yet.

**Then** paste the code into the chat with Claude, however messy, for a senior-engineer-style review. Its weak spots shape session 2.
