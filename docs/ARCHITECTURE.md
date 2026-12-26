# Technical architecture

## 1. Overview

SQL Knight is a static single-page app plus three serverless functions. Almost everything, including SQL execution, runs in the player's browser. The backend exists for nicknames and the global leaderboard, and it is the one place that decides what a score is.

```mermaid
flowchart TB
  subgraph Browser
    UI[UI layer<br/>template strings → innerHTML]
    ST[State object G<br/>progress, coins, XP, streak]
    EN[Game engine<br/>runQ · validate · rewards]
    DB[(sql.js<br/>SQLite WASM)]
    LS[(localStorage<br/>sqlknight_v6)]
    LB[GlobalLeaderboard<br/>3-tier cache]
    AN[track&#40;&#41; → gtag]
  end
  UI <--> ST
  EN --> DB
  EN --> ST
  ST <--> LS
  LB --> FN
  EN --> LB
  EN --> AN
  subgraph Netlify
    CDN[Static hosting<br/>index.html · game.js]
    FN[Functions<br/>account · submit-solution · get-leaderboard]
  end
  FN -->|service key<br/>server only| SB[(Supabase Postgres)]
  AN --> GA[Google Analytics 4]
```

## 2. Components

| Component | Responsibility |
|---|---|
| `index.html` | Page shell, SEO meta, structured data, crawlable text section, GA4 snippet, CSS |
| `game.js` | Game logic: state, rendering, engine, leaderboard client, analytics wrapper |
| `shared/game-data.js` | Level and world data and the answer checker, used by both the browser and the server so they can't disagree |
| `fx.js` | Visual effects (coin bursts and similar) |
| `account` function | Registers a nickname (unique, token-owned), renames, suggests free names |
| `submit-solution` function | Re-runs submitted answers in an isolated worker and credits coins |
| `get-leaderboard` function | Returns the top 200 with a short cache |
| `scripts/` | Build, level validation, SEO generation |
| `netlify.toml` | Build settings, redirects, security and cache headers |
| `tests/` | 438 automated tests (see [QA_STRATEGY.md](QA_STRATEGY.md)) |

## 3. Game engine

### 3.1 Content model

Worlds contain levels. Each level defines a story, a concept explainer, a schema/setup function that creates its tables, a hint, a validator, a reference solution, a coin reward and a boss flag. Setup functions build a fresh in-memory SQLite database per run, so a player can never corrupt a level's data.

### 3.2 Run-query flow

```mermaid
sequenceDiagram
  participant P as Player
  participant G as game.js
  participant S as sql.js
  P->>G: Run Query
  G->>S: new Database() + level.setup()
  G->>S: exec(player SQL)
  alt SQL error
    S-->>G: error message
    G->>G: attempts++ · boss penalty · friendly diagnosis
  else Ran OK
    G->>G: level.validate(results)
    alt Wrong result
      G->>G: attempts++ · boss penalty
    else Correct
      G->>G: award coins/XP once · update streak · save clue
      G->>G: queue answer for server verification
    end
  end
  G->>P: Feedback panel
```

- **Validation** checks the query's result set rather than the SQL text, so any query form that produces the right result passes.
- **Friendly errors:** common SQLite errors (unknown table or column, syntax, ambiguous column) are translated into specific advice.
- **Idempotent rewards:** coins and XP are credited only the first time a level is solved.
- **Daily challenge:** each submission runs on the real dataset and on an alternate seed; it must pass both. This makes simple hardcoded `SELECT 'x' UNION ...` answers fail. It does not stop someone who knows the real answer query.

### 3.3 State and rendering

A single state object `G` holds the screen, coins, XP, streak, completed-level set, current level, feedback and more. `render()` rebuilds the UI from state as an HTML string, then `bindAll()` attaches handlers, using event delegation through `data-*` attributes (`data-level`, `data-world`, `data-action`, `data-tab`). This is simple and predictable at this scale; a virtual DOM wasn't needed.

### 3.4 Persistence

Progress is saved to `localStorage` (`sqlknight_v6`) on every render. The save is the full state minus transient fields. A `storage` event listener syncs the leaderboard view across tabs.

## 4. Leaderboard and accounts

```mermaid
sequenceDiagram
  participant B as Browser
  participant A as account fn
  participant S as submit-solution fn
  participant D as Supabase
  B->>A: register nickname
  A->>D: insert (token stored as a hash only)
  A-->>B: secret token (kept in the browser)
  B->>S: answers + token
  S->>S: auth, rate limit, size limits
  S->>S: re-run each query in an isolated worker (hard time limit)
  S->>D: credit coins (optimistic locking)
  S-->>B: verified score
```

- **The server decides the score.** The browser sends queries, not totals.
- **One owner per nickname.** The token proves ownership; only its hash is stored.
- **Concurrent writes** are handled with optimistic locking, so two tabs can't double-credit.
- **Legacy scores** from before accounts existed can be claimed once, with a proof, and are capped. This is the one step that can't be fully proven, so it is limited harder per network address.
- **Read path:** memory cache, then browser storage (60 s), then `get-leaderboard` (short edge cache), then a local fallback if offline.
- **Why serverless:** the database URL and service key live only in Netlify environment variables. The browser never sees them.

## 5. Analytics layer

GA4 is installed with gtag. All custom events go through one wrapper:

```js
function track(name, params) {
  try { if (typeof window.gtag === 'function') window.gtag('event', name, params || {}); }
  catch (e) {}
}
```

The wrapper never throws and silently does nothing if the tag is blocked, so analytics failures shouldn't interrupt gameplay. Events carry level, world and result parameters. No SQL text and no nickname is ever sent. The full plan is in [ANALYTICS.md](ANALYTICS.md).

## 6. Build and deployment

```mermaid
flowchart LR
  A[Source] --> V[validate levels]
  V --> S[generate SEO files]
  S --> F[bundle functions]
  F --> E[esbuild bundle + minify]
  E --> O[javascript-obfuscator]
  O --> D[dist/]
  D -->|git push| N[Netlify]
```

- The build fails if a level's reference path doesn't pass its own checker.
- SEO files (`sitemap.xml`, `llms.txt`, structured data) are generated from one content file so they can't drift apart.
- Environment variables are set in Netlify and never committed: the database URL, the service key, and a secret used to hash network addresses.
- `game.js` is cached for 5 minutes (it isn't content-hashed, so a long cache would delay fixes).

## 7. Security model

Summary only. The full model is in [../SECURITY.md](../SECURITY.md).

| Concern | Approach |
|---|---|
| Database credentials | Server-side only, in Netlify environment variables |
| Fake scores | Server re-runs answers; the browser can't set a total |
| Nickname hijacking | Token-owned names; only a hash is stored |
| Abuse | Per-player rate limit, daily per-network cap on registrations |
| Player SQL | Runs in a throwaway in-browser SQLite database, and re-runs on the server in an isolated worker with time and memory limits |
| Injection and XSS | Name whitelist on the server, escaping on display |
| Source exposure | Bundle is obfuscated, which is friction and not a boundary. The server re-runs answers, but the level data and checks also ship in the browser bundle, so someone who knows the answers could still submit them. Rate limits and caps reduce the damage; they don't remove it. |

## 8. Known constraints

- Progress is per browser, so clearing site data resets it (the leaderboard score survives on the server).
- The SQL engine loads from a CDN, so a first visit needs internet access.
- Netlify's free plan has no web application firewall. Basic DDoS protection and TLS are included. No content security policy is set, because it could break analytics and the WebAssembly engine and I can't fully test it in a browser.
- A determined person could still fake the one-time legacy-score claim by hand, which is why it is capped and rate limited.
- The page is a client-rendered SPA, so SEO relies on meta tags, structured data and a crawlable text section.

## Design problems and how the code handles them

**Making hardcoded answers harder to pass in the daily challenge.** If a challenge only checks the output, someone can type the expected rows by hand and pass. So every daily answer runs twice, against the real dataset and against a second dataset with different values. This makes simple hardcoded-output solutions harder to pass, not impossible. I haven't extended it to the main levels yet.

**Not letting people farm coins.** Rewards are paid once per level. Replaying a solved level, or resubmitting a finished daily, doesn't pay out again.

**A leaderboard where scores can't simply be typed in.** The browser never tells the server "I have 2,000 coins". It sends the queries it ran, and the server re-runs each one against the level's data in an isolated worker with a hard time limit, then credits coins itself. There's also a per-player rate limit and a daily cap on new nicknames per network address. Details are in [SECURITY.md](../SECURITY.md). This stops made-up scores. It doesn't stop someone who knows the real answers from submitting them, because the answers ship with the game, which is why the rate limit and the caps exist.

**Nicknames that belong to someone.** Nicknames are unique. When you register one, your browser receives a secret token. The server stores only a hash of it, so nobody else can submit as you or rename you. Names are filtered to letters, numbers and a few symbols, and escaped when shown.

**A leaderboard that survives a bad connection.** Progress is written locally first and answers are queued and retried if a request fails. Reads go through memory, then browser storage, then the server, so the board still shows something when the network is flaky.

**Keeping database credentials off the client.** The Supabase service key lives only in Netlify environment variables. The browser talks to the three functions and nothing else.

**Analytics failures shouldn't interrupt gameplay.** Every tracking call goes through one wrapper that catches its own errors. If an ad blocker kills Google Analytics, the game doesn't notice. It was tested with a scripted playthrough of all 19 levels in a simulated browser (not a real-browser end-to-end test), once with analytics working and once with it blocked. The final game state matched exactly. A small error watchdog also reports unexpected JavaScript errors and a built-in self-test (`/?selftest=1`) checks every level's reference path, so I find out about breakage before players do.
