# Game design

Written from the game designer's seat. It describes the rules and the reasons, and deliberately leaves out level data and answers.

## Pillars

1. **Real SQL, real feedback.** The player's query runs on a real database. Errors are translated into useful advice.
2. **A reason to continue.** One story across all worlds. Each win reveals a clue.
3. **Low friction.** No sign-up, no setup, a first win in under a minute.
4. **Career relevance.** Each win says where the concept appears in analyst work.

## Core loop

```mermaid
flowchart LR
  A[Read the story and task] --> B[Write a query]
  B --> C{Run}
  C -->|error or wrong rows| D[Feedback, optional hint]
  D --> B
  C -->|correct| E[Explanation, coins, XP, clue]
  E --> F[Next level]
```

A second loop sits on top: a **daily challenge** with no story and no hints, a **streak**, and a **leaderboard**.

## Worlds

| World | Level of difficulty | Concepts |
|---|---|---|
| Mallow Meadows | Beginner | SELECT, WHERE, ORDER BY, LIMIT |
| Cobalt Caves | Intermediate | JOINs, GROUP BY, HAVING |
| Sky Fortress | Advanced | Subqueries, CTEs, window functions |
| Dark Castle | Expert | Indexes, EXPLAIN, NULL handling |
| The Archives | Analyst | CASE WHEN, dates, cleaning dirty data |

Each world ends in a boss that combines what the world taught. Full level list: [Curriculum](#curriculum) below.

## Economy

| Rule | Value | Design reason |
|---|---|---|
| Coins per level | 50 up to 300, rising with difficulty | Bigger wins for harder levels |
| Total from levels | 2,750 coins | Gives the leaderboard a ceiling and a "finished" state |
| XP per level | About 1.5 times the coins | A second number that moves, to feel steady progress |
| Replays | Pay nothing | Stops farming |
| Boss wrong answer | Costs 25 coins | Gives bosses stakes. Never takes you below zero |
| Hints | Cost nothing. On boss levels they unlock after 3 wrong attempts | Hints should teach, not punish |
| Solution | Unlocks after 3 attempts | Stops guessing, but nobody stays stuck for good |
| Daily challenge | +30 coins, +50 XP, once per day | A small reason to return |
| Streak | A day counts when you get a correct result on a new level or on the daily challenge. Replays, wrong answers and just opening the game don't count. No cap. Shows current streak, best streak and total days practised. The 7 dots show where you are in the current week | A streak should mean "I practised and got something right today". The daily challenge counts, so players who finish all 19 levels can still keep a streak |

## Daily challenge

Seven challenges rotate by the player's local day number. They check the answer on two datasets so a hardcoded result fails. Reset is at local midnight.

## Fairness and anti-cheat (design view)

- Rewards are paid once per level.
- The server re-runs answers before a score counts, so the board reflects play. See [SECURITY.md](../SECURITY.md).
- Validation checks the result rows, not the SQL text, so every correct approach passes.

## Feedback design

- Specific error messages instead of raw database text.
- A one-line "what the database just did" after each win.
- A coin effect and auto-advance to keep pace.
- A hint that appears by itself after repeated failures on a boss.

## Open design questions

- Is 25 coins the right boss penalty? The data will say if bosses cause drop-off.
- Does an uncapped streak motivate people, or does losing a long one feel too harsh? There is no grace day or streak freeze yet, on purpose, until data shows how people react to a break.
- Would a short tutorial level before level 1 help or only add friction?
- Should hard levels offer a second, harder variant for people who finish fast?

## Curriculum

5 worlds · 19 levels · 5 boss fights · 2,750 coins available from levels

Difficulty runs from beginner to analyst. Each world ends with a boss that combines the world's concepts.

| # | World | Level | Concept | Coins | Boss |
|---:|---|---|---|---:|:---:|
| 1 | Mallow Meadows (beginner) | First Steps | SELECT, FROM | 50 | |
| 2 | | The Filter Gate | WHERE | 60 | |
| 3 | | The Ranking Hall | ORDER BY, LIMIT | 70 | |
| 4 | | Boss: Mallow King | WHERE + ORDER BY + LIMIT chained | 150 | ⚔️ |
| 5 | Cobalt Caves (intermediate) | The Bridge of JOINs | INNER JOIN | 80 | |
| 6 | | The Empty Castle | LEFT JOIN, IS NULL | 90 | |
| 7 | | The Counting Cavern | GROUP BY, COUNT, SUM | 100 | |
| 8 | | Boss: Cobalt Wyvern | HAVING, AVG | 180 | ⚔️ |
| 9 | Sky Fortress (advanced) | Subquery Spire | Subqueries | 120 | |
| 10 | | The CTE Tower | CTEs (WITH) | 130 | |
| 11 | | Window Function Tower | RANK() OVER() | 140 | |
| 12 | | Boss: Sky Dragon | CTE + JOIN + Window function | 220 | ⚔️ |
| 13 | Dark Castle (expert) | The Index Dungeon | CREATE INDEX | 160 | |
| 14 | | The EXPLAIN Chamber | EXPLAIN QUERY PLAN | 170 | |
| 15 | | Boss: Lord NullPointer | COALESCE, NULL handling | 300 | ⚔️ |
| 16 | The Archives (analyst) | The Sorting Chamber | CASE WHEN | 140 | |
| 17 | | The Timestamp Vault | Date functions (strftime) | 150 | |
| 18 | | The Dirty Ledger | LOWER, TRIM on dirty data | 160 | |
| 19 | | Boss: The Archivist | CASE WHEN + GROUP BY + messy data | 280 | ⚔️ |

### Teaching design

- **Learn by doing:** a short concept panel and a "peek at the data" schema view, then the learner writes the query.
- **Real feedback:** SQLite error messages are translated into specific advice (unknown table or column, syntax, ambiguous column).
- **Explanation after success:** each solved level shows a one-line explanation of what the database did (for example "Sorting always happens before limiting").
- **Career relevance:** each level carries a Hot / Common / Advanced badge that links the concept to interview and daily analyst work.
- **Cleaning before analysing:** World 5 uses dirty data on purpose, because real analyst work starts with cleaning.
- **Gradual composition:** bosses combine earlier concepts (for example CTE + JOIN + window function in the Sky Dragon fight).

### Daily challenges

Seven challenges rotate by the player's local day. They have no story or hints and are validated against two datasets.

1. Find all plumbers
2. Top 5 citizens by coins
3. Count citizens per occupation
4. Orders above average amount
5. Citizens with no orders
6. Rank all citizens by coins
7. Total spend per citizen (include zeros)

Reward: +30 coins and +50 XP, claimable once per day. The challenge rolls over at the player's local midnight.

### Economy

| Item | Rule |
|---|---|
| Level reward | Fixed coins per level, XP = 1.5 × coins; paid once per level |
| Boss penalty | −25 coins per failed boss attempt (to a floor of 0) |
| Daily reward | +30 coins, +50 XP, once per day |
| Leaderboard rank | Total coins |
| Streak | Counted on days a new level or the daily challenge is solved. No cap |
