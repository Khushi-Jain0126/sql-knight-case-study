# Measurement framework

What "success" means for SQL Knight, the questions that tell me whether I'm getting there, the events that answer them, and an honest check of whether the tracking I have is enough. Written from the product analytics seat. The event definitions themselves are in [DATA_DICTIONARY.md](DATA_DICTIONARY.md).

## The short version

- **North Star: weekly active solvers.** People who get at least one thing right (a new level or the daily challenge) in a 7-day window. Not visits, because a visit can be a bounce. Not sign-ups, because there are none.
- **Five questions, in order:** Do they start? Do they win once? Do they come back? Do they keep progressing? Does the game actually teach?
- **Status:** all 26 events went live on 20 December 2026; before that the game had only GA4's automatic tracking. None of the new data has been analysed yet, so this document is a plan.
- **Verdict on the tracking:** the funnel and learning events cover the first four questions. The habit loop (streaks), time on a level and segmenting by early progress needed extra events and fields, which section 6 lists with the reason for each.
- **The bigger limit isn't events, it's sample size.** At about 170 users, percentages are leads, not results. Section 8 says how to read small numbers.

## 1. What success looks like

A game like this succeeds if people **learn something and want to return**. I split that into four things I can measure:

| Outcome | Plain meaning | Measured by |
|---|---|---|
| Activation | A new visitor gets one correct query | Share of new users with a first `level_complete` |
| Retention | They come back and do something right again | Returning solvers by weekly cohort |
| Progression | They keep going through the worlds | Funnel across levels and bosses |
| Learning | They get better, not just further | Fewer errors and attempts per level as a player advances |

Everything else (traffic, sessions, time on site) is a supporting number, not a goal.

## 2. North Star and its inputs

**Weekly active solvers (WAS)** = distinct users with at least one `level_complete` (new level) or `daily_challenge_complete` in the week.

It moves when any of these move, which makes it a good place to look for the cause:

```
WAS (this week) = new solvers this week  +  returning solvers this week

new solvers       = new visitors who solve a level this week (roughly new visitors x the share who solve one; some solve on a later visit)
returning solvers = solvers from earlier weeks x the share who solve again this week
```

How often an active player plays (days per week) doesn't change this count of people. It shows up in the depth numbers instead (levels per solver).

I'd rather track one number honestly than a dashboard of twenty.

## 3. The questions, by stage

Each question names the decision it informs. If a number wouldn't change what I do, I don't track it.

### Acquisition: who arrives, and are they the right people?

| Question | Metric | Events and fields | Decision it informs |
|---|---|---|---|
| Where do players come from? | Users by first-touch source | `first_visit` and GA4's built-in first-user source and medium and the `first_source` field sent on the five key events (not yet registered in GA4, see the data dictionary) | Where to spend effort |
| Which sources bring people who actually play? | Activation rate by source | `level_complete` by first-user source and medium | Stop channels that bring bouncers |
| Is search working? | Impressions, clicks, queries | Search Console (not GA4) | Which pages to build |

### Activation: do they get a first win?

| Question | Metric | Events | Decision |
|---|---|---|---|
| How many visitors start playing? | `game_start` / new users | `game_start` | Is the landing page earning the click? |
| How many get their first correct query? | First-session activation rate | `level_start` (level 1), `level_complete` (level 1) | If low, fix level 1 before anything else |
| Where do first-timers get stuck? | Level 1 attempts and error types | `query_run` (`result`, `error_type`, `attempt`) | Better hints or error messages |
| How long does a first win take? | Time from first visit to first win | Funnel time in GA4 (see section 4) | Is the first minute too slow? |

### Retention: do they return?

| Question | Metric | Events | Decision |
|---|---|---|---|
| Do people come back within a week? | **7-day return rate**: of new users who solved a level, the share who solve another level or the daily challenge on any of days 1 to 7 after their first visit (only cohorts whose 7 days are over). **D1/D7/D30** are the stricter versions: the share who return on exactly that day | Cohort exploration with `level_complete` as the return event, daily cohorts | Whether the product has a habit |
| Do they come back *and do something*? | Returning solvers, not returning visitors | `level_complete`, `daily_challenge_complete` | Avoids counting people who open and leave |
| Does the daily challenge bring people back? | Daily participation among returning users | `daily_challenge_open`, `daily_challenge_complete` | Whether to invest in dailies |
| Do streaks help? | Retention of players with a streak of 2+ vs without | Needs streak events (gap, section 6) | Whether to add streak features |

### Engagement and progression: do they keep going?

| Question | Metric | Events | Decision |
|---|---|---|---|
| Where do players drop out? | Level-by-level funnel | `level_start`, `level_complete` | Which level to fix first |
| Do bosses cause quitting? | Drop-off after a boss `level_start` | `level_start` (`is_boss`), `level_complete` | Tune the 25-coin penalty |
| How far does a typical player get? | Distribution of `levels_done` per user | `level_complete` | Where "most players end" |
| Do people finish worlds? | World completion rates | `world_complete` | Pacing |
| How often does an active player play? | Days active per week | Needs a days-played signal (gap) | Frequency, a retention driver |

### Learning quality: is the game teaching?

| Question | Metric | Events | Decision |
|---|---|---|---|
| Are players getting faster? | Attempts per level, by order the player met them | `level_complete.attempts` | Is difficulty rising too fast? |
| Do the same mistakes disappear? | Share of `sql_error` by `error_type`, early vs late levels | `query_run` | Which concept needs better teaching |
| Do hints help? | Completion rate for hint users vs not | `hint_used`, `level_complete.hint_used` | Rewrite hints, or move them earlier |
| Is the solution used as a shortcut? | `solution_viewed` per level | `solution_viewed` | Is a level too hard or too unclear? |
| Do players read the lesson? | Concept panel opens vs completion | `concept_open` | Whether the lesson text earns its space |

Be careful: hints and solutions go with difficulty. Players who struggle use them more, so higher completion among hint users is a relationship, not proof that hints work.

### Social and community

| Question | Metric | Events | Decision |
|---|---|---|---|
| Do players want a public identity? | Nickname join rate | `leaderboard_join` / `game_start` | Whether the leaderboard is worth more work |
| Is the prompt the problem? | Skip rate | `leaderboard_skip`, `leaderboard_join_click` | Timing of the nickname prompt |
| Do players with a nickname return more? | Retention of joiners vs non-joiners | `leaderboard_join` as a segment | Whether identity drives retention |

### Product health

| Question | Metric | Events | Decision |
|---|---|---|---|
| Is the game working? | Errors per 100 sessions | `js_error`, `sql_engine_error` | Fix before any growth work |
| Do the deployed levels match the server? | Failed self-tests | `selftest_run.failed` | Roll back |

## 4. How to read retention and cohorts in GA4

GA4's built-in retention report counts someone as "back" if they show up and do anything. That flatters the number. Use **Explore** instead.

1. **Cohort exploration:** cohort inclusion by first-touch date. Return criteria: the event `level_complete` (and a second run with `daily_challenge_complete`). Metric: active users. Two readings, and they are not the same thing:
   - **Daily cohorts, "Day 7" column** is a strict D7: people who came back on exactly day 7. At a few hundred users it is mostly zeros and noise.
   - **Weekly cohorts, "Week 1" column** is the calendar week *after* the joining week, so someone who joined on a Sunday is measured days earlier than someone who joined on a Monday. It is **not D7.** Use it as a rough weekly signal and don't label it D7.
   For a small site the number to report is the 7-day return rate defined in section 3: it can be computed from the BigQuery export (first `level_complete` date per user, then any later solve within 7 days). Count a cohort only once its full 7 days have passed.
2. **Funnel exploration:** steps are `first_visit`, `game_start`, `level_start` for level 1, `level_complete` for level 1, then the first boss. Switch on "elapsed time" to see how long each step takes.
3. **Path exploration:** start from `level_start` of a hard level and look at what comes next. Quit, hint, error, or retry?
4. **Segments:** build "solved at least one level", "has a nickname", "returned on another day". Compare them.

Before these work, register `level_id`, `hint_used`, `replay` and `daily_title` as custom dimensions, alongside the ones listed in the [event dictionary](DATA_DICTIONARY.md). Without `level_id` you can only filter levels by name. Dimensions only collect from the day they're created.

### Reading the new fields without fooling yourself

| Field | What it is | What it isn't | How to read it |
|---|---|---|---|
| `attempts` (on `level_complete`) | Runs in the visit where the level was first solved, including the correct one | Not a lifetime total, and not counted for players who quit | Median among finishers, shown beside the level's completion rate. A level with low attempts and a low completion rate is hard, not easy |
| `attempt` (on `query_run`) | Run number in this visit | | Use to see how many tries before a hint is opened |
| `active_seconds` | Tab-visible seconds since the level opened, capped at 1,800 | Not thinking time (an open tab counts), and on `query_run` it is cumulative for the visit | Median and percentiles, never the plain average. Compare levels, not people |
| `levels_done` | Levels solved at that moment | A total | Take the max per user |
| Hint use vs finishing | A relationship | Proof that hints help | Players who struggle more also use hints more. Don't claim cause |

### What these measures can't tell me

- **Weekly active solvers counts activity, not learning.** Someone can solve levels with hints and learn little. Nothing here measures SQL ability yet.
- **First-day levels solved (`d1_levels_solved`)** shows how far someone got, not how well they understood.
- **Replays are barely visible.** `level_complete` fires only for the first solve, so repeat practice shows up only as `level_start` with `replay = true`.
- **GA4 visitors and leaderboard players can't be joined.** That's deliberate for privacy, so the two populations will differ and I shouldn't mix their counts.
- **167 users is too few** for segment-level conclusions.

## 5. A weekly view: eight numbers

One screen, same eight numbers each week, each with the previous week next to it.

| # | Number | Why it's here |
|--:|---|---|
| 1 | New users | Top of the funnel |
| 2 | Activation rate (new users who win once) | The most important conversion |
| 3 | Weekly active solvers (North Star) | The headline |
| 4 | 7-day return rate of the cohort that joined 8 to 14 days ago | The habit signal |
| 5 | Levels completed per active solver | Depth of engagement |
| 6 | Hardest level (most attempts, or largest drop-off) | Where to work next |
| 7 | Daily challenge completions | The return hook |
| 8 | Errors per 100 sessions | Health |

Review monthly for the bigger picture: source quality, world completion, error-type mix, and what I changed last month and what moved.

## 6. Are the current events enough?

**Short answer:** the funnel, learning, return-hook, leaderboard and health events cover acquisition, activation, progression, difficulty and health. The habit loop, time on a level and early-progress segmentation each needed their own addition, listed below.

### What the core events cover well

| Area | Covered by |
|---|---|
| Funnel | `game_start`, `world_select`, `level_start`, `level_complete`, `world_complete`, `game_complete` |
| Friction and learning | `query_run` (result, error type, attempt), `hint_used`, `solution_viewed`, `schema_open`, `concept_open` |
| Return hook | `daily_challenge_open`, `daily_challenge_complete` |
| Social | `leaderboard_join`, `leaderboard_skip`, `leaderboard_join_click` |
| Health | `sql_engine_error`, `js_error`, `selftest_run` |

### What was added to close the gaps

These went in together, so their data starts on the same day. Nothing can be backfilled.

| Gap | What I added | Notes |
|---|---|---|
| Streaks invisible | `streak_extended` {`streak_days`, `best_streak`, `total_days`, `streak_trigger` (level or daily), `is_new_best`}. `streak_reset` {`previous_streak`, `best_streak`, `days_away`}. `streak_risk_shown` {`streak_days`} | `streak_reset` fires on the first open after a streak of 2+ days has lapsed, once per lapse. It only counts people who came back. People who never came back are found in the database (recipes below) |
| No time on a level | `active_seconds` on `query_run` and `level_complete` | Seconds the tab was visible since the level opened. Pauses while the tab is hidden. Capped at 1,800 |
| No streak context on return | `streak_days` on `game_start` | The streak the player walks in with |
| No early-progress signal | User property `d1_levels_solved` | New levels solved on the player's first local day, then frozen. Not set for players who already had progress before it existed |
| Failed syncs | `sync_failed` {`sync_reason`: rejected, server_error or auth, `levels_pending`} | Once per reason per failure run. An offline player can't send anything, so "offline" is not a reason; offline shows up as the gap between solved and verified levels in the database |
| Nickname rejections | `nickname_error` {`nickname_reason`: taken, not_allowed, invalid or busy} | Never the name. Auto-generated names that collide are not counted |
| Own traffic in the data | `?internal=1` once in my own browser sets `traffic_type=internal` | `?internal=0` undoes it. Since 22 December the same flag also stops the browser sending anything to GA4 or the leaderboard. Used for a GA4 internal-traffic filter, tested before it is switched on |

Left out on purpose: bands such as `levels_done_band` (they change as the player plays, so they would split one person across groups), `has_nickname`, and `days_since_last_visit` (GA4 and the lapse recipes give it).

One fix went in with them: `daily_challenge_complete` now fires only when the daily reward is actually paid, so it counts people per day, not repeat solves.

Sharing events (`share_click`) wait until there is a share feature.

### Lapsed players: the ones the tag can't see

A lapsed player never opens the game again, so no event fires. Look in the database instead.

Registered players whose last active day is 7 to 30 days ago, by how far they got:
```sql
select bit_count(solved::bit(32)) as levels_solved, count(*) as lapsed_players
from leaderboard
where last_day between floor(extract(epoch from now())/86400) - 30
                   and floor(extract(epoch from now())/86400) - 7
group by 1 order by 1;
```

Lapsed players by streak they left with:
```sql
select streak, count(*) as lapsed_players
from leaderboard
where last_day < floor(extract(epoch from now())/86400) - 7
group by 1 order by 1;
```

In GA4 with the BigQuery export (from the day it is linked), users whose last event is `streak_extended` and who have no event for 7 days are the lapsed streakers. Compare their `streak_days` with the returners in `streak_reset`.

Take a weekly snapshot of the leaderboard table so you can see who moved, not only where they are now.

### Not a gap, but a limit: GA4 undercounts

- **Ad blockers** stop analytics for some people, so GA4 will always undercount, probably most among technical visitors, who are exactly the audience for a SQL game.
- **Cleared browser data** makes a returning person look new.
- **Players on several devices** look like several people.

### The server database as a second source

Players with a nickname exist in the database, which blockers can't touch. It holds when each player registered (`created_at`), their last active day (`last_day`), their streak, and which levels they solved (`solved`, a bitmask). That is retention data for registered players that doesn't depend on the browser tag. Read-only queries for the Supabase SQL editor:

Weekly active registered players:
```sql
select count(*) from leaderboard
where last_day >= floor(extract(epoch from now())/86400) - 6;
```

Share of registered players who joined 7 or more days ago and were last active at least 7 days after joining. This is a rough survivorship-biased figure: it only covers players who registered a nickname, and `last_day` counts UTC days while the game's streaks use local days. Use it to compare weeks, not as the headline retention number:
```sql
select
  count(*) filter (where last_day >= floor(extract(epoch from created_at)/86400) + 7)::float / nullif(count(*),0) as still_active_after_7d,
  count(*) as eligible_players
from leaderboard
where created_at < now() - interval '7 days';
```

Levels solved per player:
```sql
select bit_count(solved::bit(32)) as levels_solved, count(*) as players
from leaderboard group by 1 order by 1;
```

Two cautions. Players who registered before the leaderboard update have a `created_at` equal to the day that update ran, not their real join day, and no `last_day` until they play again, so keep them out of the retention query (filter on `token_hash is not null` and on `created_at` after the update date). The queries also assume a recent Postgres, which Supabase provides, since `bit_count` needs version 14 or later.

Check the two sources against each other now and then. If they disagree wildly, trust the database for registered players and treat GA4 as the view of everyone else.

## 7. Questions to ask when something changes

| What moved | First question | Then |
|---|---|---|
| Activation dropped | Did a source change, or did level 1 break? | Check `js_error`, then the source mix |
| Retention dropped | Did the new cohort come from a different source? | Compare cohorts by source before blaming the product |
| One level's attempts jumped | Did I change that level or its data? | Check the release before assuming players got worse |
| Daily participation fell | Did the daily change or reset time move? | Compare by weekday |
| Sessions fell but solvers didn't | Fewer bounces, or tracking broke? | Check DebugView and the server count |

## 8. Reading small numbers honestly

About 170 users in the first 7 months is too few for most percentages.

- Below about 30 users in a group, report **counts**, not percentages.
- Compare **weeks**, not days. A single post on LinkedIn can double a day.
- Look for large, consistent differences, not small ones.
- One cohort is an anecdote. Three consecutive weekly cohorts pointing the same way is a signal.
- Pair numbers with five 20-minute conversations or screen-watched sessions. The data says where, the people say why.
- Set targets only after four weeks of baseline. A target pulled from another product's benchmark would be a guess.

## 9. What I'd do first

1. **Done on 21 December:** the custom dimensions and metrics were registered in GA4 from the list in [DATA_DICTIONARY.md](DATA_DICTIONARY.md), which is the only registration list. GA4 collects a parameter only from the day it is registered.
2. Build the first funnel and the first cohort exploration, with an hour each, once a few weeks of data exist.
3. Start the eight-number weekly view and write it in a log.
4. Run the three database queries once a month and compare them with GA4.
5. After four weeks, set targets for activation and the 7-day return rate.
6. Still open: raise event data retention to 14 months, and keep the internal-traffic rule in Testing until I've seen it work, because Active cannot be undone. BigQuery is linked but has no history, because the export can't be backfilled.
