# Product brief: SQL Knight

## 1. Problem

Most people who start learning SQL stop early. Common reasons:

- Tutorials feel like dry exercises with disconnected toy tables.
- Quizzes often check keywords rather than running real SQL, so learners never meet real errors.
- Platforms ask for sign-up before showing any value.
- Learners can't see how a concept connects to a job, so motivation fades.

## 2. Solution

A free browser game where every level is a real SQL problem inside one continuous story. The learner plays a knight who must rescue Princess Data, following Lord NullPointer's scheme through the kingdom to the final boss. Each correct query reveals a clue, so the reason to continue is wanting to see what happens next.

**Value proposition:** learn SQL by doing, with real execution, a reason to come back tomorrow, and an explicit link to interview relevance.

## 3. Target users

| Segment | Need | How SQL Knight helps |
|---|---|---|
| Aspiring data analysts | Pass SQL interviews | Each win shows a career-relevance badge; the curriculum ends with analyst tasks |
| Bootcamp students | Retain what they learned | Story and boss fights give a reason to keep practising |
| Data-engineering students | Fluency in JOINs, CTEs, window functions | Dedicated advanced world with a composed boss level |
| Product and business analysts | Practical SQL without heavy courses | Short levels, instant feedback, no setup |
| Tutorial quitters | A hook that sticks | Narrative, streaks, daily challenge |

## 4. Feature set

| Feature | Description |
|---|---|
| Live SQL engine | SQLite in WebAssembly. Real errors, real result tables |
| Story and clues | Every level reveals a clue that links to the next |
| 5 worlds, 19 levels | Beginner → Analyst progression, see [Curriculum](GAME_DESIGN.md#curriculum) |
| Boss battles | One per world. Wrong answers cost 25 coins; the hint unlocks after 3 failed attempts |
| Hints and solutions | Hint button on every level; solution locks until 3 attempts (or level done) |
| Concept and schema panels | "Peek at the data" and a short concept explainer per level |
| Career badges | Hot / Common / Advanced label with interview context after each win |
| Dirty-data world | World 5 uses messy data: inconsistent casing, stray spaces, text timestamps |
| Daily challenge | A new problem each day, no story or hints, +30 coins +50 XP, validated on two datasets |
| Streak system | Streak counts days you got something right (a new level or the daily challenge). No cap. The HUD shows current streak, best streak and total days practised, with 7 dots for the current week |
| Global leaderboard | Ranked by coins; unique nickname owned by a secret token, no email or sign-up. Scores are verified on the server |
| Resume and persistence | Progress saved in the browser; "Continue Quest" returns to the right level |
| Mobile support | Responsive layout, safe-area support, sticky Run button |

## 5. Game design

- **Progression:** worlds unlock in order; a level unlocks when the previous one is solved.
- **Economy:** coins and XP per level (total 2,750 coins across all levels). Boss levels pay most. Replays don't pay again.
- **Stakes:** boss errors cost coins; the daily reward can be claimed once per day.
- **Pacing:** correct answers show an explanation, spawn a coin effect, then auto-advance.
- **Fairness:** rewards are paid once per level, the server re-runs answers before a score counts, and daily answers are validated against an alternate dataset.

## 6. Success metrics

North Star: **weekly active solvers**, meaning people who solve a new level or the daily challenge in a 7-day window. It is defined in full in [MEASUREMENT_FRAMEWORK.md](MEASUREMENT_FRAMEWORK.md). Activation (a new player solving one level) and boss completion are inputs and supporting measures, not separate North Stars.

| Stage | Metric | Event |
|---|---|---|
| Acquire | Sessions by source / medium | automatic |
| Start | % of users who press Start or Continue | `game_start` |
| Activate | % of new users who solve a first level | `level_complete` (level 1) |
| Engage | % of starters who complete level 1; boss completion rate | `level_complete` |
| Learn | Attempts per level; error-type mix; hint and solution rate | `query_run`, `hint_used`, `solution_viewed` |
| Retain | 7-day return rate of new players who solved a level | `level_complete` |
| Compete | % who join the leaderboard | `leaderboard_join` |
| Finish | Game completion rate | `game_complete` |

Details and queries are in [ANALYTICS.md](ANALYTICS.md).

## 7. Baseline (7 May – 19 Dec 2026, before the 20 December release)

| Metric | Value |
|---|---|
| Active users | 167 |
| Sessions | 342 |
| Avg. engagement time | about 86 s per active user (foreground time) |
| Top sources (sessions) | Google organic 145 · Direct 139 · Instagram 36 · LinkedIn 14 · ChatGPT 3 |
| Geography | Mostly Indian cities; a few users elsewhere (country totals not in the export) |

Read these as directional only; first-time users came mostly from Direct (101), Instagram (28) and Google organic (23); the sample is small. See [ANALYTICS.md](ANALYTICS.md) for interpretation.

## 8. Roadmap

Ordered by what the evidence so far supports. Effort and impact are my own estimates, not measurements.

| When | Item | Why now or later | Effort | Impact |
|---|---|---|---|---|
| Now | Review the first four weeks of gameplay events | The first real data on where players stop; every later item depends on it | Low | High |
| Now | Watch five new players play, unaided | Analytics say where people leave, not why | Low | High |
| Next | Spoiler-free shareable progress | One person sharing on Instagram brought about 28 of 167 users, more than anything I posted myself | Medium | High |
| Next | More daily challenges (7 rotate today) | The cheapest return hook I have; content only | Low | Medium |
| Next | Extend the two-dataset answer check to the main levels | Closes the main remaining gap in score integrity | Medium | Medium |
| Next | Measurement-led tuning of difficulty and hints | Needs the data from the first item | Low | Medium |
| Later | Cross-device progress sync | Real value for returners, but a large change and needs accounts | High | Medium |
| Later | World 6: Analytics Engineering | More content only helps if people finish what exists | High | Low until completion data exists |
| Later | Instructor mode, two-player race, self-hosted SQL engine | No evidence of demand yet | High | Unknown |

I haven't set numeric success thresholds yet. With 167 users I'd be guessing. After four weeks of the new events I'll set them from the baseline, for example a target for the share of new players who solve level 1, and use them to decide what to change.

## 9. Risks and open questions

| Risk | Mitigation / next step |
|---|---|
| Low traffic limits what the data can prove | Grow acquisition (UTM-tag all shared links; track which channels bring players who actually solve a level; Instagram brought the most social users so far) |
| Unclear how many people return (GA4's new and active user counts can't give a clean figure) | Measure where players stop; strengthen streak and daily-challenge loops |
| The problem and the audiences come from my own experience, not research | No interviews or survey yet. The five-player session above is the first step |
| Learning isn't measured | The data shows activity and progress, not SQL ability. A later check on an unseen dataset would be needed |
| Product-market fit isn't established | 167 users; 28 first-time users came from one Instagram share. Treat as early interest, not fit |
| Coins reward participation, not proficiency | The leaderboard ranks coins earned; it doesn't rank SQL skill |
| Boss penalty (25 coins) may discourage trying things | Watch drop-off after a boss starts; reconsider if it shows |
| Hints and solutions can inflate apparent progress | `hint_used` is recorded on level completion, so unaided solves can be separated |
| Answers could be shared | Source kept private; the server verifies answers; daily challenge validated on two datasets |
| Leaderboard integrity | Server re-runs submitted answers, per-player rate limit, per-address registration cap. See [SECURITY.md](../SECURITY.md) |

## 10. Competitive landscape

A short summary. It is based on public marketing pages and general knowledge, not a fresh review, so it can miss features and may be out of date. Re-check each competitor before quoting anything here.

### How the market sits

| Type | Examples | What they do well | Gap I'm aiming at |
|---|---|---|---|
| Course platforms | DataCamp, Codecademy | Breadth, structure, certificates | Paywalls and sign-up before value, and exercises without a story |
| Practice and interview sites | LeetCode, HackerRank, StrataScratch | Large banks of real questions | Little teaching, no narrative, can feel like work |
| Tutorial sites | W3Schools, SQLBolt | Free and quick | Light on feedback and replay value |
| SQL games | SQL Murder Mystery, SQL Noir, SQL Protocol, QueryCase | A story and a hook | Often a single case, or narrower coverage |

The corner of "free, in-browser, no sign-up, story across the whole SQL path up to window functions and dirty data" is thin, not empty. SQL Protocol and QueryCase are the closest I found, and neither is a clean match.

### Where SQL Knight stands out

- One story across 19 levels, from SELECT to cleaning messy data
- Real execution with translated error messages
- No sign-up, and a daily challenge and leaderboard
- A career note after each win

### Where it falls behind

- Far fewer levels than the big platforms
- No certificates or learning paths
- Progress is stored in the browser, not across devices
- A story is easy for anyone to copy. The advantage has to be polish and community, not the idea.

### What this means for the roadmap

Win the first 30 seconds, then the second visit. Breadth can come later. See the roadmap in [PRODUCT.md](PRODUCT.md).

## 11. Related

[Decision log](DECISIONS.md) · [Game design](GAME_DESIGN.md)
