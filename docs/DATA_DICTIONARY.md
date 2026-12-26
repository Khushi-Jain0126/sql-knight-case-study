# Data dictionary (GA4)

Written from the data analyst's seat: what each event means, when it fires, which fields it carries, and how to read it. **This file is the single source of truth for event names, parameters and GA4 registration.** The tracking plan and example queries are in [ANALYTICS.md](ANALYTICS.md); what to ask of the data is in [MEASUREMENT_FRAMEWORK.md](MEASUREMENT_FRAMEWORK.md). If another page disagrees with this one, this one wins.

## Rules that apply to every event

- Event names are `snake_case`, under 40 characters. Parameter values are under 100 characters.
- No SQL text, no nicknames, no email. Level and world identifiers only.
- All events go through one wrapper that never throws, so a blocked tag can't break the game.
- Gameplay events exist only from the date they shipped. Anything before that has only GA4's automatic data.
- **Status:** all 26 events, `active_seconds`, `streak_days` on `game_start` and the `d1_levels_solved` property went live on 20 December 2026 and none existed before. Their detail fields collect only from 21 December, the day they were registered in GA4. None of that newer data has been analysed yet.

## Event catalogue (26)

| # | Event | Group | Fires when | Parameters | Key event |
|--:|---|---|---|---|:--:|
| 1 | `game_start` | Funnel | Start or Continue pressed on the landing page | `is_returning` (bool), `levels_done` (0 to 19), `streak_days` | ✅ |
| 2 | `world_select` | Funnel | A world is opened | `world_id` | |
| 3 | `level_start` | Funnel | A level opens | `level_id`, `level_name`, `world_id`, `world_name`, `is_boss`, `replay` | |
| 4 | `query_run` | Learning | Run pressed | level params + `result` (`correct`, `wrong_answer`, `sql_error`), `error_type`, `attempt`, `active_seconds` | |
| 5 | `level_complete` | Funnel | A level solved for the first time | level params + `attempts`, `hint_used`, `coins_earned`, `levels_done`, `active_seconds` | ✅ |
| 6 | `world_complete` | Funnel | Last level of a world solved | `world_id`, `world_name` | |
| 7 | `game_complete` | Funnel | All 19 levels solved | `total_coins`, `streak` (current streak in days, no longer limited to 7) | ✅ |
| 8 | `hint_used` | Learning | Hint opened | level params + `attempts` | |
| 9 | `solution_viewed` | Learning | Unlocked solution opened | level params + `attempts` | |
| 10 | `schema_open` | Learning | "Peek at the data" opened | level params | |
| 11 | `concept_open` | Learning | Concept panel opened | level params | |
| 12 | `daily_challenge_open` | Retention | Daily challenge opened | `daily_title` | |
| 13 | `daily_challenge_complete` | Retention | Daily solved and the reward paid (once per day) | `daily_title`, `reward_granted` (always true) | ✅ |
| 14 | `leaderboard_join` | Social | Nickname saved | `levels_done` | ✅ |
| 15 | `leaderboard_skip` | Social | Nickname prompt skipped | `levels_done` | |
| 16 | `leaderboard_join_click` | Social | "Set nickname" clicked on the board | none | |
| 17 | `tab_view` | Navigation | Quest or Leaderboard tab opened | `tab_name` | |
| 18 | `progress_reset` | Retention | Reset confirmed | `levels_done` | |
| 19 | `sql_engine_error` | Health | SQL engine failed to load | `stage` | |
| 20 | `js_error` | Health | Unexpected JavaScript error caught by the watchdog | `error_kind`, `error_message` (short), `error_where`, `screen`, `level_id` | |
| 21 | `selftest_run` | Health | Built-in self-test run (`/?selftest=1`) | `levels` (checked), `failed` | |
| 22 | `streak_extended` | Retention | A new practice day is counted | `streak_days`, `best_streak`, `total_days`, `streak_trigger` (`level`, `daily`), `is_new_best` (bool) | |
| 23 | `streak_reset` | Retention | First open after a streak of 2+ days lapsed (once per lapse) | `previous_streak`, `best_streak`, `days_away` | |
| 24 | `streak_risk_shown` | Retention | The "streak at risk" banner shown (once per visit) | `streak_days` | |
| 25 | `sync_failed` | Health | Score sync failed for a reason other than being offline | `sync_reason` (`rejected`, `server_error`, `auth`), `levels_pending` | |
| 26 | `nickname_error` | Health | A nickname was refused | `nickname_reason` (`taken`, `not_allowed`, `invalid`, `busy`) | |

**User property:** `d1_levels_solved`, the number of new levels solved on the player's first local day. It freezes after that day and is not set for players who already had progress when it was introduced.

## Field definitions

| Field | Type | Meaning |
|---|---|---|
| `level_id` | number | 1 to 19, in play order |
| `world_id` | number | 0 to 4 |
| `is_boss` | bool | Last level of a world |
| `replay` | bool | The level was already solved before this visit |
| `attempt` | number | Run count on this level in this visit, counting this run |
| `attempts` | number | Runs in the visit where the level was first solved, **including** the correct run. It restarts each time the level is opened, so it is not a lifetime total |
| `result` | enum | `correct`, `wrong_answer` (ran, wrong rows), `sql_error` (database refused it) |
| `error_type` | enum | A coarse class such as `syntax`, `no_such_table`, `no_such_column`, `ambiguous_column` |
| `reward_granted` | bool | Always true: the event only fires when the daily reward is paid |
| `active_seconds` | number | Seconds the tab was visible since the level was opened (paused while hidden, capped at 1,800). It is time with the tab open, not proof of thinking, and on `query_run` it is cumulative for the visit, not per run |
| `streak_days` | number | Current streak in days at that moment |
| `sync_reason` | enum | `rejected` (server refused an answer), `server_error`, `auth` (token no longer valid) |
| `nickname_reason` | enum | `taken`, `not_allowed`, `invalid`, `busy`. The name itself is never sent |
| `levels_done` | number | Levels solved at that moment |
| `streak` | number | Same as `streak_days`, kept under its older name on `game_complete` only |
| `traffic_type` | string | Set to `internal` by `?internal=1`, used to filter my own visits. Not set for anyone else |
| `traffic_source`, `traffic_medium` | string | Where this visit came from, classified in the browser (for example `direct` / `none`). Sent only on the five key events |
| `first_source` | string | Where the player's very first visit came from, kept in the browser so a later direct visit doesn't overwrite it. Sent only on the five key events |
| `traffic_campaign` | string | The campaign tag on the link, when there is one |

## GA4 setup that goes with it

- **Key events:** `game_start`, `level_complete`, `game_complete`, `daily_challenge_complete`, `leaderboard_join`.
- **Custom dimensions (event scope):** `level_id`, `level_name`, `world_name`, `is_boss`, `hint_used`, `replay`, `result`, `error_type`, `tab_name`, `daily_title`, `reward_granted`, `streak_trigger`, `is_new_best`, `sync_reason`, `nickname_reason`, `streak_days`, `levels_done`. User scope: `d1_levels_solved`.
- **Custom metrics (event scope):** `attempts`, `coins_earned`, `levels_done`, `streak_days`, `best_streak`, `total_days`, `previous_streak`, `days_away`, `levels_pending`, `active_seconds`.
- **Traffic fields:** `traffic_source`, `traffic_medium`, `first_source` and `traffic_campaign` are sent on the five key events. They are **not registered** as GA4 custom dimensions, so today they appear in the BigQuery export but not in GA4 reports. Register `first_source` if I want activation by source inside GA4; GA4's own first-user source and medium cover the rest.

## Reading the data: pitfalls

| Pitfall | What to do |
|---|---|
| `level_complete` fires once per level per player, `query_run` fires every run | Don't divide one by the other as a "success rate". Use `attempts` on `level_complete`, and read it with the pitfall below |
| `attempts` and `active_seconds` only exist for players who finished the level | They describe finishers, so they under-state difficulty because players who gave up aren't in them. Read them next to the completion rate, and prefer the median to the average |
| `active_seconds` has a 1,800 s cap and a long tail | A few left-open tabs pull the average up. Use the median or percentiles |
| Replays inflate `level_start` | Filter `replay = false` for funnels |
| `levels_done` is a snapshot, not a total | Use the max per user for progress |
| Small sample | Under a few hundred players, treat rates as leads |
| Reports lag about 24 hours | Use DebugView to check a change the same day |
| Data-centre traffic | Filter bot-like locations in explorations |

## Questions this data can answer

1. Where do players quit? (`level_start` to `level_complete` by `level_id`)
2. Which levels take the most tries? (median `attempts` among finishers, next to completion rate)
3. What do players get wrong most? (`error_type` mix)
4. Is hint use associated with finishing? (a relationship, not proof)
5. Do boss penalties lose people? (drop-off after a boss `level_start`)
6. Does the daily challenge bring people back? (`daily_challenge_open` by returning users)
7. Is the game healthy? (`sql_engine_error`, `js_error`, `selftest_run.failed`)
