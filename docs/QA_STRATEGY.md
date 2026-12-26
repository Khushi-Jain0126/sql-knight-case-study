# QA strategy and bug history

The checks I use before a build ships, and the bugs that have been found and fixed, because a bug history says more about quality than a promise does. The source repository (private) has 438 automated tests that run before every release. This page is about thinking.

## What I'm most afraid of

In order:

1. **A level nobody can pass.** The player loses trust in the whole game.
2. **A site that deploys but shows nothing.** Silent failure is worse than a loud one.
3. **A leaderboard I can't trust.** It's the only shared thing in the game.
4. **Analytics that quietly break the game.** The measurement must never change the product.
5. **A story that contradicts the data.** Small, but it makes the game feel careless.

The test plan follows that list.

## Bugs that shaped the process

These are real. Each one changed how I test.

| What went wrong | Why it mattered | What I changed |
|---|---|---|
| The old build script ended with a fallback that always reported success. A failed build could publish an empty site. | Silent failure. The scariest class. | The build now fails loudly and checks its own output exists. |
| Five levels built different random data each time they ran. | Players saw different data from one run to the next, and the server couldn't have verified answers at all. | All five are seeded. A test now checks that levels are repeatable. |
| Some daily challenge checks only looked at the shape of the result, so trivial queries returned a pass. | A "pass" that proves nothing. | Checks now verify contents, and the daily challenge runs on two datasets. |
| Every query run leaked a small database in the browser. | Slow, then broken, on long sessions. | Fixed, and long sessions are now part of manual checks. |
| Four story clues stated facts that the level's own data contradicted. | Players who read carefully would notice. | A test fails if a clue stops matching the data. |
| A tampered save file could set values the server would reject forever. | A player could lock themselves out. | Saved data is validated and whitelisted on load. |
| Player-typed text could appear unescaped in error messages. | A self-inflicted script injection. | All echoed text is escaped. |
| A failed server write was reported as success. | A score silently lost. | Honest failure messages, and failed writes are retried, not forgotten. |

The pattern: most of my worst bugs were **silent**. I now test for things that fail quietly more than things that fail loudly.

## Evidence: the last full run

Run on 24 December 2026 with Node's built-in test runner (`npm test`). 438 tests, 438 passed, 0 failed. By suite:

| Suite | Tests | What it covers |
|---|---:|---|
| Levels | 232 | Every level's reference solution passes, wrong answers fail, data and story rules |
| Daily challenges | 79 | All 7 daily challenges on both datasets |
| Server | 63 | Answer verification, limits, nickname rules, account and score endpoints |
| Streaks | 27 | Streak maths across dates, resets and old saves |
| Search files | 18 | Sitemap, structured data and crawlable page stay in step with the game |
| Tracking | 11 | The timers and lapse logic behind the analytics events |
| Story | 8 | Story and clue consistency |

These tests run in the private repository, so this table is my report of the run, not something a reader can re-run from here.

They cover level answers, daily challenges, server-side verification (forged fields, replays, rate, time and memory limits, races, nickname rules), streak logic, and the wiring of analytics events. They do **not** cover real-browser behaviour, phones, or what happens when an ad blocker stops Google Analytics. The ad-blocker case was checked once with a separate scripted playthrough, not by these tests.

## Not done

- Real-device phone testing and screen-reader testing.
- A real-browser end-to-end test of the first two minutes of play.
- An independent security review.
- Load or abuse testing at scale.
- A practised restore of the leaderboard database from a backup.

## Test layers

| Layer | Catches | Where |
|---|---|---|
| Level validation | A broken or unsolvable level | Runs before every build, and blocks deploys |
| Automated tests | Regressions in levels, the daily challenge, the server, the SEO files | Every release |
| Scripted playthrough | Anything that breaks the full path from landing to the final boss | Every release |
| Analytics-blocked run | Tracking that interferes with play | Every analytics change |
| In-app self-test (`/?selftest=1`) | Differences between my machine and the live site | After each deploy |
| Manual pass on phone and desktop | Layout, touch, feel | Planned for every release |

## Severity scale

| Level | Meaning | Response |
|---|---|---|
| S1 | The game can't be played, or scores are corrupted | Stop everything, roll back, fix |
| S2 | A level can't be completed, or the leaderboard is wrong | Fix within a day |
| S3 | Wrong text, a visual glitch, a confusing message | Next release |
| S4 | A polish idea | Backlog |

## Manual test matrix (planned)

The checklist for a hand-run pass each release. Its point is to cover the combinations tests can't. It is a checklist to follow, not a record of runs.

| Area | Cases |
|---|---|
| New player | First visit with empty storage, play through level 1, set a nickname, skip a nickname |
| Returning player | Close and reopen mid-level, "Continue Quest" returns to the right place |
| Boss | Wrong answer deducts coins and never goes below zero, hint unlocks after 3 misses |
| Daily | Claim once, can't claim twice in the same day |
| Network | Offline first load, flaky network on submit, blocked analytics |
| Devices | Small phone, large phone, laptop |
| Reset | Reset progress clears what it should and nothing else |

## Known issues I'm living with

- Visual layout has been tested in a simulated browser, not on real devices.
- No screen reader testing.
- The SQL engine loads from a CDN, so a CDN outage means a failed first load. There's a second source as a fallback, and an error message instead of a spinner.
- If someone clears their browser storage they lose the key to their nickname.
- A player who looks up the answers and solves the levels honestly can still earn the coins. No browser game can stop that, so the leaderboard has a maximum score.

## What I'd add next

A real-browser end-to-end test (Playwright) for the first two minutes of play. It's the biggest hole in my current coverage.
