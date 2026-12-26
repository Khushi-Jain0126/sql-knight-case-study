# Learning design

What a player should be able to do after each world, and the reasons the levels come in the order they do. I left out the exact tasks and answers on purpose.

## The teaching pattern

Every level repeats the same five beats, so a player doesn't spend effort learning the interface and can spend it on SQL:

1. **Story** sets a small problem in plain language ("the town crier needs…").
2. **Concept panel** gives a few sentences and one short example.
3. **Schema peek** shows the actual tables.
4. **Attempt** runs on a real database and returns real rows or a real error.
5. **Explanation** says in one line what the database just did.

The explanation is the part I care about most. A correct answer without the *why* is a lucky guess with a coin attached.

## Objectives by world

The "mistake" column is where I expect people to slip, from experience with SQL. Only the first row is something the game explicitly says.

| World | After finishing, a player can… | A common mistake it addresses |
|---|---|---|
| Mallow Meadows | read from a table, filter rows, sort and limit them | Believing `LIMIT` happens before sorting. The game's explanation says sorting always comes first |
| Cobalt Caves | combine two tables, find rows with no match, count and sum by group, filter groups | Typical beginner slips here: `WHERE` instead of `HAVING`, and losing unmatched rows with the wrong join (my expectation, not measured) |
| Sky Fortress | write a subquery, name a step with a CTE, rank rows with a window function | Layering a query step by step instead of one tangled statement |
| Dark Castle | create an index, read a query plan, handle NULL safely | Treating NULL as a value you can compare with `=` (expected slip, not measured) |
| The Archives | bucket values with `CASE`, work with text dates, clean messy text before grouping | Trusting a column is tidy because it looks tidy. The level uses deliberately messy data to show this |

## Why this order

- **Filtering before joining.** A join is two ideas at once (what to combine, and on what). A player who is still shaky on `WHERE` will blame the wrong thing when it fails.
- **GROUP BY before subqueries.** Aggregation is where most people first feel SQL's set-based thinking. Subqueries build on it.
- **Window functions after CTEs.** CTEs teach naming a step. Window functions are much easier once a player is used to building a query in layers.
- **Performance and NULL late.** They matter, but a beginner can't feel why until they've written enough queries to be bitten.
- **Messy data last.** It's the most "job-like" skill, and it needs every earlier tool to finish the boss.

## Bosses are exams, not bigger levels

Each boss combines the concepts from its world into one question and costs coins for a wrong answer. A player who can pass one has shown they can *compose* ideas, which is a different skill from using each one alone.

## Feedback as teaching

| Situation | What the game does | Why |
|---|---|---|
| Table or column doesn't exist | Names the missing thing and points to the schema | Most beginner errors are spelling, not logic |
| Ambiguous column | Tells the player to prefix it with the table name | Introduces qualifying, a habit they'll need in every join |
| Query runs but the result is wrong | Shows that the answer isn't right and counts the attempt, without giving the solution | The mismatch is the lesson |
| Hints | Always available on normal levels. On boss levels they unlock after 3 wrong attempts. The solution unlocks after 3 attempts | Stuck isn't the same as learning |
| Correct | One line on what the database did | Turns an answer into understanding |

## A deliberate design choice: results, not text

The game checks whether the *rows* are right, so a player can write the query their own way. Two people who solve the same level differently both pass. Checking text would punish good habits that happen to look different.

## What I haven't proven

I believe this order works. I haven't measured it. These are the questions the data should answer:

- Do players who open the concept panel finish more often? (`concept_open` against `level_complete`.)
- Which level has the most attempts before a first win?
- Do hints help, or do people just stop? I'm not claiming either yet.

## Gaps

- No placement test, so a player who already knows SQL still starts at the beginning.
- No review mode for a level already finished.
- Only SQLite syntax. A player moving to another database will meet differences I don't explain.
- Nothing yet on writing readable SQL (formatting, naming).
- No revision or spaced repetition: a concept is practised when it's taught and then rarely again.
- No check that players can use a concept on a dataset they haven't seen.
- Finishing a level with a hint or the solution looks the same as solving it alone in the progress bar. The data keeps `hint_used`, so the two can be told apart in analysis.
- I don't know whether the explanations after each win improve retention. Not tested.
