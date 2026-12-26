# Analytics and measurement

This document covers how SQL Knight is measured: the baseline collected before the 20 December release, the tracking plan, and the questions each metric answers.

- **Tool:** Google Analytics 4 (web stream), installed with gtag.js
- **Baseline window:** 7 May 2026 – 19 Dec 2026 (227 days), everything before the 20 December release
- **Gameplay event tracking:** all 26 custom events are new on 20 December 2026. Before that the game sent only GA4's automatic events. GA4's custom dimensions were only registered on 21 December and events aren't retroactive, so there is no usable gameplay-level history yet.

---

## 1. Baseline report (automatic GA4 data only)

### Overview

| Metric | Value |
|---|---|
| Active users | 167 |
| New users | 168 (GA4 counts new and active users on different rules, so new can exceed active) |
| Sessions | 342 (about 2 per active user) |
| Page views | 452 (about 1.3 per session) |
| Event count | 1,558 (about 9 per active user) |
| Avg. engagement time | about 86 s per active user (time the page was in the foreground; not per session) |

Bounce rate is left out on purpose: the page title changed during SEO work, so views are split across five title variants and the rate differs between them (about 53% and 40% on the two biggest).

### Traffic sources

| Source / medium | Sessions | Share of sessions | First-time users |
|---|---:|---:|---:|
| google / organic | 145 | 42% | 23 |
| (direct) / (none) | 139 | 41% | 101 |
| instagram (l.instagram.com) / referral | 36 | 11% | 28 |
| linkedin.com / referral | 14 | 4% | 7 |
| chatgpt.com / ai-assistant | 3 | 1% | 3 |
| facebook.com and m.facebook.com / referral | 3 | 1% | 3 |
| bing / organic | 1 | <1% | 1 |
| lnkd.in / referral | 1 | <1% | 1 |

By channel group, the 168 new users were Direct 101, Organic Social 39, Organic Search 25 and AI Assistant 3.

### Audience

- **Where:** mostly Indian cities (Jaipur 14, Bengaluru 10, Delhi 9, Mumbai 8, Hyderabad 7, Jodhpur 7, Udaipur 7). The export lists cities, not countries, so there's no country percentage. A few single-user US data-centre towns (Ashburn, Boardman, Prineville) suggest some automated traffic.
- **Device:** four of the five most common screen sizes are phones. Browsers: Chrome 112 users, Safari 25, in-app browsers 18 (Android WebView 10, Safari in-app 8), Edge 4, Samsung Internet 3, Firefox 2.
- **Language:** English 162 of 167.

### Findings

1. **Google organic and direct are the two largest doors**, about 83% of sessions together.
2. **Google organic is 42% of sessions but only 14% of first-time users.** A lot of Google sessions probably come from people returning via search, but I haven't verified that.
3. **Instagram is the biggest social source** (28 first-time users, 36 sessions), ahead of LinkedIn. These came from a software engineer sharing the game on his Instagram story on 29 and 30 Nov, not from anything I posted. The earlier LinkedIn lead (most sessions per user among the first 80 users) did not hold up at 167 users.
4. **AI assistants refer a little traffic** (3 users). Small and early.
5. **The August relaunch is the start.** 24 new users arrived before 12 Aug (20 in May to July, the first version); 143 since. The relaunch with a better build went in over 11 to 13 Aug (then a single `index.html`); GA4 shows 8 and 5 new users on 12 and 13 Aug, so the timing fits. GA4 doesn't record game version, so the split is by date only.
6. **Visits are bursty.** Activity on 104 of 227 days. The biggest day was 29 Nov (27 new users, then 8 on 30 Nov), which matches the two days of the Instagram story. The other spikes (mid-August, 16 Dec) are untraced. Monthly new users: May 10, Jun 5, Jul 5, Aug 36, Sep 17, Oct 29, Nov 51, Dec 14 (to the 19th).
7. **About one in nine users opened the game inside another app's browser.**
8. **No gameplay detail exists for this window.** No conversion was defined, so GA4 couldn't report any outcome. This drove the tracking plan below.

> **Sample-size caveat:** 167 users is too few for percentages to be stable, and one spike day shapes a lot of it. These findings are hypotheses to test, not conclusions. New custom fields only collect from 21 Dec, the day they were registered.

---

### Two versions in one window

The window covers two versions of the game. The first version was quietly live from May and drew 24 new users before 12 August (20 of them between May and July), some of them surely friends and my own testing. I relaunched between 11 and 13 August with a much better build than the one before (at that point the whole game still lived in a single `index.html`; the separate `game.js` came later), and 143 of the 167 users arrived from 12 August onwards. So the numbers below are mostly about the relaunched game. GA4 doesn't record which version someone played; I'm splitting by my own release date.

### How to read these figures

- **Two different denominators.** *Sessions by source* counts visits (342). *First-time users by source* counts people (167). One says where each visit came from, the other where each person first arrived from, so don't compare them directly. Both sit on the 167 active users GA4 reports; its "new users" figure (168) uses a different rule.

- **Engagement time** is GA4's average engagement time per active user, meaning time the page was in the foreground. It isn't time per session, and it isn't time spent solving levels.
- **The sources differ by view.** "Sessions by source" counts visits. "First-time users" counts where each person first came from. Google organic is 42% of sessions but only about 14% of first-time users, which means a lot of the Google sessions are people coming back through search. I haven't checked that, so it's a hypothesis.
- **Direct** means GA4 couldn't tell where the visitor came from. It includes links shared in chat apps and email and anything I didn't tag.
- **Country figures are missing.** My export lists cities, not countries. The city list is mostly Indian, but I won't put a percentage on it.
- **GA4's user counts don't line up exactly.** It reports 167 active users and 168 new users, because the two are counted on different rules. So I don't report a "returning users" figure; I can't build a clean one from this export.
- **I left out bounce rate.** The page title changed several times during SEO work, so views are split across five title variants and the rate differs between them (53% on one, 40% on another). A single number would hide that.

### Limits of this baseline

- 167 people is a small sample, and one spike day shapes a lot of it.
- The window ends on 19 December. New events and fields only collect data from the day they were registered in GA4 (21 December), so 20 December has the new events without their detail fields.
- The 1,558 events in this window are GA4's automatic ones, so they count page views, sessions and engagement, not gameplay.
- Google organic shows about 6 sessions per first-time user against about 1.4 for direct. Part of that is probably me testing the game from my own browser, and I didn't keep my own visits out of the numbers, so treat Google's session share with caution. Bots from data-centre towns are also unfiltered.
- GA4's "new users" (168) and the first-touch table (167 active users) use different rules, so the source and channel tables differ by one (Organic Search shows 25 in one and 24 in the other).

**Keeping the data.** GA4's BigQuery export can't be backfilled, so I've linked it now and the first daily table should appear about a day later. BigQuery's free sandbox deletes tables after roughly 60 days, so the plan is to copy each finished month into my own Supabase table and keep it there. The queries in this document are illustrative examples written for the standard GA4 export format, and I haven't run them against live data yet. With 167 users, I treat everything on this page as clues to test, not proof.

---

## 2. Tracking plan

Field-by-field definitions are in [DATA_DICTIONARY.md](DATA_DICTIONARY.md). What to ask of the data, and where the tracking falls short, is in [MEASUREMENT_FRAMEWORK.md](MEASUREMENT_FRAMEWORK.md).

Every event is sent through one safe wrapper (see [Architecture §5](ARCHITECTURE.md)). No SQL text, nicknames or other personal data are sent.

### Events

There are 26 events. Their names, parameters and GA4 registration are listed once, in [DATA_DICTIONARY.md](DATA_DICTIONARY.md), so they can't drift apart. In groups:

| Group | Events |
|---|---|
| Funnel | `game_start`, `world_select`, `level_start`, `level_complete`, `world_complete`, `game_complete` |
| Learning | `query_run`, `hint_used`, `solution_viewed`, `schema_open`, `concept_open` |
| Retention | `daily_challenge_open`, `daily_challenge_complete`, `progress_reset`, `streak_extended`, `streak_reset`, `streak_risk_shown` |
| Social | `leaderboard_join`, `leaderboard_skip`, `leaderboard_join_click` |
| Navigation | `tab_view` |
| Health | `sql_engine_error`, `js_error`, `selftest_run`, `sync_failed`, `nickname_error` |

Key events (conversions): `game_start`, `level_complete`, `game_complete`, `daily_challenge_complete`, `leaderboard_join`.

### Status

| Part | Status |
|---|---|
| All 26 events, `active_seconds`, `d1_levels_solved` | Live since 20 Dec 2026; detail fields collect from 21 Dec; not analysed yet |
| GA4 to BigQuery export | Linked; collects only from the day it was linked; no history |
| BigQuery queries below | Written, **not yet run** |
| Retention and cohort analysis | Planned, needs more days of data |

### Metrics and the decisions they inform

| Question | Metric | Decision it drives |
|---|---|---|
| Does the landing page convert? | `game_start` ÷ users | Rework hero / first screen |
| Where do players quit? | Funnel: `level_start` → `level_complete` by level | Fix the hardest or most confusing level |
| Which levels are too hard? | Median `attempts` among finishers **and** the level's completion rate (finishers alone hide who gave up) | Rebalance hints and story text |
| What do learners get wrong? | `error_type` mix (`syntax`, `no_such_column`, ...) | Improve error messages and concept panels |
| How does hint use relate to finishing? | Completion rate with vs. without `hint_used` (a relationship, not proof that hints cause completion) | Adjust when hints appear |
| Do boss penalties frustrate? | Drop-off after a boss `level_start` | Tune the 25-coin penalty |
| Is retention improving? | 7-day return rate of new users who solved a level (definition in [MEASUREMENT_FRAMEWORK.md](MEASUREMENT_FRAMEWORK.md) §4) | Daily-challenge and streak changes |
| Is the leaderboard motivating? | `leaderboard_join` rate; completion of joiners vs. non-joiners | Promote or redesign it |
| Is the tech healthy? | `sql_engine_error` count | Self-host the SQL engine |

### Level funnel

```mermaid
flowchart LR
  A[Users] --> B[game_start]
  B --> C[level_start: Level 1]
  C --> D[level_complete: Level 1]
  D --> E[Boss 1 complete]
  E --> F[world_complete: World 1]
  F --> G[game_complete]
```

---

## 3. BigQuery examples

These are illustrative examples written for the standard GA4 BigQuery export format. They have not been run against live data. To use them, link GA4 to BigQuery (Admin → Product links → BigQuery) and replace `PROJECT` and `DATASET`.

**Players reaching each level**

```sql
SELECT
  (SELECT value.int_value FROM UNNEST(event_params) WHERE key = 'level_id') AS level_id,
  COUNT(DISTINCT user_pseudo_id) AS players_completed
FROM `PROJECT.DATASET.events_*`
WHERE event_name = 'level_complete'
GROUP BY level_id
ORDER BY level_id;
```

**Difficulty by level (attempts to solve, finishers only)**

This only counts players who solved the level, so on its own it makes hard levels look easier than they are. Read it beside the number of players who started the level.

```sql
SELECT
  (SELECT value.int_value FROM UNNEST(event_params) WHERE key = 'level_id') AS level_id,
  ROUND(AVG((SELECT value.int_value FROM UNNEST(event_params) WHERE key = 'attempts')), 2) AS avg_attempts,
  APPROX_QUANTILES((SELECT value.int_value FROM UNNEST(event_params) WHERE key = 'attempts'), 2)[OFFSET(1)] AS median_attempts,
  COUNT(*) AS completions
FROM `PROJECT.DATASET.events_*`
WHERE event_name = 'level_complete'
GROUP BY level_id
ORDER BY level_id;
```

**What kinds of errors do learners make?**

```sql
SELECT
  (SELECT value.string_value FROM UNNEST(event_params) WHERE key = 'error_type') AS error_type,
  COUNT(*) AS occurrences
FROM `PROJECT.DATASET.events_*`
WHERE event_name = 'query_run'
  AND (SELECT value.string_value FROM UNNEST(event_params) WHERE key = 'result') = 'sql_error'
GROUP BY error_type
ORDER BY occurrences DESC;
```

---

## 4. Limits and honest caveats

- **No retroactive gameplay data.** The whole baseline window has only page-level and session-level data.
- **Small sample.** Wait for a few hundred players before trusting level-by-level rates.
- **Direct traffic is ambiguous.** Add UTM parameters to shared links.
- **Possible bots.** Filter data-centre locations when analysing.
- **Standard reports lag.** GA4 custom events can take about 24 hours to appear in standard reports; DebugView is immediate.
- **Privacy.** Only gameplay metadata is collected. No SQL text or nicknames are sent to analytics.
