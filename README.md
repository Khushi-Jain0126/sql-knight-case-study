<div align="center">

<img src="docs/assets/banner.png" alt="SQL Knight: learn SQL by rescuing Princess Data" width="720">

# ⚔️ SQL Knight

**A SQL learning game I designed, shipped and set up to measure, with AI as my coding partner.**

[**▶ Play it here**](https://sqlknight.netlify.app/?utm_source=github&utm_medium=referral&utm_campaign=portfolio_readme) (free, no signup, takes a minute to try)

</div>

---

As a data analyst, SQL is the tool I use most, and what I wanted was practice I'd actually look forward to opening again tomorrow. So I designed SQL Knight myself, a story-driven SQL game, and built it with AI as my implementation partner. I owned the product, the design and the measurement, and this page walks through how and why.

You play a knight whose job is to rescue Princess Data, following the trail of Lord NullPointer's scheme through the kingdom to the final boss, The Archivist. Every level is a real SQL problem. You type a query, it runs on a SQLite database inside your browser, and a right answer earns coins and unlocks the next clue.

<div align="center">

<img src="docs/assets/gameplay-mobile.gif" alt="SQL Knight on a phone: the landing page, writing a first query, a correct answer, a defeated boss and the global leaderboard" width="300">

<sub>SQL Knight on a phone-sized screen: a first query, a correct answer, a defeated boss, then the global leaderboard. The other players on the leaderboard are demo accounts, not real people.</sub>

</div>

- **Product:** 5 worlds, 19 levels, 5 bosses, a daily challenge, streaks and a global leaderboard. No login.
- **Stack:** vanilla JavaScript, SQLite compiled to WebAssembly, Netlify Functions, Supabase, Google Analytics 4.
- **Engineering:** leaderboard scores are verified on the server, which re-runs each answer. The private source repo has 438 automated tests covering level answers, daily challenges, server-side answer checking and its limits, streak logic and the analytics wiring (see [QA strategy](docs/QA_STRATEGY.md)).
- **Data work:** a GA4 baseline of 167 users, 26 gameplay events added on 20 December, and a measurement plan for what comes next.
- **My role:** product owner and analyst. I came up with the idea, designed the game, made the product and tracking decisions, and own the analytics. AI generated much of the code (see [My role and use of AI](#my-role-and-use-of-ai)).

## What I've found so far

- **Two doors bring most visits:** Google (42% of sessions) and direct links (41%). 28 of the 167 first-time users came from Instagram links, and the biggest spike (29 to 30 November) lines up with a software engineer sharing the game on his Instagram story.
- **It's a phone game.** Four of the five most common screen sizes are phones, and about one in nine users opens it inside another app's browser.
- **No gameplay finding yet.** The gameplay events only went live on 20 December. Whether the game teaches SQL, and whether people come back, is still open. The [status table](#built-tested-measured-planned) below separates what's proven from what isn't.

**Start with these five.** They show the thinking best:

| Read | What you'll find |
|---|---|
| [Product brief](docs/PRODUCT.md) | The problem, who it's for, the decisions I made and how I define success |
| [UX decisions](docs/UX_DESIGN.md) | What I designed for the first minute and for phones, and what I haven't proven yet |
| [Analytics framework](docs/ANALYTICS.md) | The baseline from GA4 and the tracking plan |
| [Event dictionary](docs/DATA_DICTIONARY.md) | All 26 events, their fields, and how not to misread them |
| [Measurement plan](docs/MEASUREMENT_FRAMEWORK.md) | The North Star, the questions I'll ask in order, and how I'll measure retention |

---

## What it's like to play

You land on a story scene and a task. Say the town crier needs a list of citizens. You write a query and hit Run, and the game shows what the database returned. If you make a mistake, you get the actual error, translated into something useful:

> *Table "citizen" doesn't exist. Open the schema (👀) to see available table names.*

When you get it right, the game spells out in one line what the database just did, shows why the concept matters in real analyst work, and drops the next clue into the story. The difficulty climbs from `SELECT` and `WHERE` through JOINs, GROUP BY, subqueries, CTEs, window functions and indexes, and ends in a world of deliberately messy data, with inconsistent casing, stray spaces and text timestamps, because cleaning data is a big part of real analyst work.

---

## How it's built

The game and SQL engine run entirely in the player's browser. The only backend is for the leaderboard and nicknames: three Netlify Functions connected to Supabase.

```mermaid
flowchart LR
  A["Player's browser<br/>game + SQLite database<br/>running in the browser"] -->|answers, nickname| B["Three Netlify Functions<br/>(account, verify answers, read board)"]
  B --> C[("Leaderboard database")]
  A -->|usage events| D["Google Analytics 4"]
```

The choices that matter most:

- **Scores can't simply be typed in.** The browser sends the queries it ran, and the server re-runs each one in an isolated worker with a time and memory limit, then credits coins itself. This stops made-up scores. It doesn't stop someone who knows the real answers from submitting them, because the answers ship with the game, which is why rate limits and caps exist.
- **The SQL engine is SQLite in the browser** ([sql.js](https://sql.js.org)): real execution, with no query server to run or defend.
- **Analytics can't break the game.** Every tracking call goes through one wrapper that catches its own errors. A scripted playthrough of all 19 levels, with analytics working and then blocked, ended in the same game state. It ran in a simulated browser, not a real-browser end-to-end test.
- **The daily challenge is checked on two datasets**, so typing the expected rows by hand fails. I haven't extended that to the main levels yet.
- **Nicknames belong to their owner** through a secret token the server stores only as a hash.

The rest, with sequence diagrams, the build pipeline and each design problem, is in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

---

## My role and use of AI

I initiated SQL Knight and designed its story, mechanics, levels, progression and user experience. I used AI as an implementation partner to generate much of the application code and serverless functions, but I didn't accept its output as it came. I turned my ideas into requirements, reviewed the results against the experience I wanted, caught design decisions that didn't feel right, and iterated until the product behaved as intended. I also set up and integrated Supabase, Netlify, Google Analytics 4 and the SEO code, and I tested the game locally and checked the deployed version against what I expected.

**I owned:** the concept, requirements, game design, user experience, integration decisions, analytics requirements and the decision to ship.
**AI helped with:** generating code and serverless functions, debugging, and supporting tests and documentation.

---

## Product decisions and hypotheses

These are bets I'm testing, not proven results. 167 users is too few to confirm any of them.

- **No signup.** Every step before the first win loses people, so you can be writing SQL within seconds.
- **Real execution instead of multiple choice.** Real errors teach more than a green tick, and it's closer to an interview.
- **A daily challenge with no hints and no story.** It's short, and I hope it gives people a reason to come back. I can't tell yet.
- **Private source repository.** The level answers are part of the client-side game, so I keep the source private. The production bundle is obfuscated, which adds friction but isn't a security boundary. Scores don't depend on secrecy, because the server verifies them.

More in [docs/PRODUCT.md](docs/PRODUCT.md) and the [decision log](docs/DECISIONS.md).

---

## What the data says so far

**GA4, 7 May to 19 December 2026 (227 days), before the 20 December release.** This is my baseline. It covers two versions of the game: the first version was quietly live from May and drew 24 new users, and I relaunched with a much better build between 11 and 13 August, after which 143 of the 167 users arrived.

| | |
|---|---|
| Active users | 167 |
| Sessions | 342 (about 2 per active user) |
| Average engagement time | about 86 seconds per active user |
| Sessions by source | Google organic 42%, Direct 41%, Instagram 11%, LinkedIn 4% |
| Where first-time users came from | Direct 101, Instagram 28, Google organic 23, LinkedIn 8, others 7 |
| Browsers | Chrome 67%, Safari 15%, in-app browsers 11% |
| Where users are | Mostly Indian cities (Jaipur, Bengaluru, Delhi, Mumbai, Hyderabad lead) |

**Reading the two source tables:** *sessions by source* counts visits (342) and says where each visit came from. *First-time users* counts people (167) and says where each person arrived from the very first time. They answer different questions, so don't compare them directly. Both are built on the 167 active users GA4 reports for the period; GA4's own count of *new* users is 168 because it uses a different rule.

What I'd say about it, and what I wouldn't:

- **Google is 42% of sessions but only about 14% of first-time users**, so many Google sessions are probably people returning through search. That's a hypothesis I haven't checked. Part of it may also be my own testing, because I didn't keep my own visits out of the numbers.
- **The relaunch is where growth started**: new users went from 5 a month in June and July to 36 in August. I can't separate how much came from the better build and how much from telling people it existed.
- **One person's share matters more than my posting.** The Instagram spike brought 27 new users on 29 November and 8 on 30 November. It likely explains much of it, but 35 arrived on those days against 28 first-time Instagram users overall, so some came by other routes.
- **An earlier lead didn't hold up.** LinkedIn looked like the best channel on a smaller sample and looks ordinary at 167. That's why I treat small-sample patterns as leads.
- **I couldn't see inside the game.** Until 20 December the game sent only GA4's automatic events, so I can say who visited but not who finished a level. That's the mistake worth admitting: I'd plan measurement before launch next time.
- **What I left out on purpose:** bounce rate (the page title changed during SEO work, so it varies by title), a country percentage (my export lists cities, not countries), and a "returning users" figure (GA4's new and active counts can't give a clean one).

The reading notes, limits and the plan for keeping the data are in [docs/ANALYTICS.md](docs/ANALYTICS.md).

---

## Questions the gameplay data will answer

These are questions to investigate once a few weeks of the new events exist. They are not findings.

- Where do players abandon the game, and on which level?
- Which levels have the lowest completion rate, and how many attempts do finishers need?
- How often are hints used, and by whom?
- Do players come back on separate days, and what brings them back?
- Does difficulty line up with dropping out?

The plan for answering them is in the [measurement plan](docs/MEASUREMENT_FRAMEWORK.md).

---

## What changed in December 2026

- **20 December:** scores are verified on the server and the leaderboard table is locked; streaks count the daily challenge with no 7-day cap; 26 gameplay events and a first-day progress property went live; answer checking got time and memory limits.
- **22 December:** a loading cover replaced a one-second flash of page text, the landing copy got shorter, and a test mode (`?internal=1`) keeps my own visits out of the data.

The reasons and the full list are in the [changelog](CHANGELOG.md).

---

## Built, tested, measured, planned

Which claims have evidence behind them, and which don't:

| Area | Status | Evidence |
|---|---|---|
| The game: 5 worlds, 19 levels, daily challenge, streaks, leaderboard | **Live** | Playable at the link above |
| Server-checked leaderboard and answer limits | **Live** since 20 Dec 2026 | In the private source repository |
| 438 automated tests | **Passing** at release | Cover: every level's answer, the daily challenges, server verification (forged scores, replays, rate and memory limits, nickname rules), streak maths, and that analytics events are wired in and send no nickname or SQL text. Don't cover: a real browser, phones, or an ad-blocker (that was one separate scripted check). They run in the private repository, so I can show them on request |
| 26 analytics events | **Live** since 20 Dec 2026 | Detail fields collect from 21 Dec; none of the new data has been analysed yet |
| Traffic baseline (167 users) | **Measured** | GA4 export, 7 May to 19 Dec 2026 |
| Retention, level funnel, difficulty by level | **Planned** | Needs a few weeks of the new events first |
| Whether the game actually teaches SQL | **Not measured** | The data shows activity and progress, not ability |
| User research on the problem and audiences | **Not done** | The problem comes from my own experience as an analyst |
| Product-market fit | **Not established** | 167 users; 28 first-time users came from one Instagram share |
| BigQuery queries in the analytics doc | **Written, not run** | The export was only just linked and has no history |
| Usability testing with new players | **Not done** | Described in [UX decisions](docs/UX_DESIGN.md) as the next step |
| Two-dataset answer check on the main levels | **Planned** | Today only the daily challenge has it |

---

## What's next

First the four weeks of gameplay data and a five-player usability session, then more daily challenges, spoiler-free progress sharing and the two-dataset check on the main levels. The ordered roadmap, with reasons, is in the [product brief](docs/PRODUCT.md).

---

## More detail, by role

This repository is documentation only; the source code is in a private repository (see [why](docs/DECISIONS.md)).

| If you're a... | Read |
|---|---|
| Short on time | This page, then the [Product brief](docs/PRODUCT.md) |
| Product owner | [Product brief](docs/PRODUCT.md) (includes the competitive landscape), [Decision log](docs/DECISIONS.md) |
| Data analyst | [Measurement plan](docs/MEASUREMENT_FRAMEWORK.md), [Analytics](docs/ANALYTICS.md), [Event dictionary](docs/DATA_DICTIONARY.md) |
| Game designer | [Game design and curriculum](docs/GAME_DESIGN.md) |
| UX designer | [UX decisions](docs/UX_DESIGN.md) |
| Teacher or instructional designer | [Learning design](docs/LEARNING_DESIGN.md) |
| QA or test engineer | [QA strategy and bug history](docs/QA_STRATEGY.md) |
| Web or backend developer | [Architecture](docs/ARCHITECTURE.md), [Security](SECURITY.md) |
| Privacy-minded player | [Privacy](docs/PRIVACY.md) |

Also: [Changelog](CHANGELOG.md).

---

## About me

I'm Khushi Jain, a data analyst. I took SQL Knight from the first idea to a live product: the concept, the game design, the data and the measurement. I'm happy to talk through any of it.

- LinkedIn: [linkedin.com/in/khushijain0126](https://www.linkedin.com/in/khushijain0126/)
- Email: [khushijain0126@gmail.com](mailto:khushijain0126@gmail.com)

<sub>© 2026 Khushi Jain. All rights reserved. See [LICENSE](LICENSE).</sub>
