# Security

SQL Knight is a free browser game with a small backend. This page explains the threats I considered and the controls in place, at a level that's safe to publish. It doesn't list internal limits, secrets or level answers.

## Reporting a problem

Please email the address on the README instead of opening a public issue. I'll reply as soon as I can. This is a one-person project, so there's no bug bounty.

## What I protect

| Asset | Why it matters |
|---|---|
| Database credentials | They would let someone edit the leaderboard directly |
| Leaderboard integrity | A board full of fake scores is worthless |
| Nickname ownership | Players shouldn't be impersonated or renamed |
| Players' browsers | Nicknames are shown to other players |

## Threats and controls

| Threat | Control |
|---|---|
| Credential leak | The service key lives only in Netlify environment variables. The browser has no database key. |
| Fake scores by editing the page or calling the API | The browser sends queries, not totals. The server re-runs every query against the level's own data in an isolated worker with a hard time limit, then credits coins itself. |
| Runaway or malicious queries | Length limit (enforced in the editor and on the server), a cap on answers per request, a time limit that kills the worker, and a cap on the SQL engine's own memory. A review found that a time limit alone doesn't stop a query that eats memory, so the memory cap was added and is covered by a test that fails without it. |
| Hijacking a nickname | Names are unique. Registration returns a secret token that the server stores only as a hash. |
| Spam registrations | Daily cap on new nicknames per network address. Addresses are stored only as a salted hash. |
| Rapid-fire submissions | Per-player rate limit. |
| Two tabs crediting twice | Optimistic locking on writes, and rewards are paid once per level. |
| Abuse of the old-score claim | One-time claim with a proof, a cap on the amount, and a tighter per-address limit. This is the weakest step, because the old data can't be fully proven. |
| Abusive or look-alike nicknames | New nicknames are checked on the server for abuse, for pretending to be the game or its staff, and for look-alike letters from other alphabets. Names already on the board are not re-judged. The word list is a small starter set that grows as I see real names. |
| Script injection through nicknames | The server keeps only letters, numbers, spaces and a few symbols, and the browser escapes names on display. |
| Clickjacking | Pages can't be framed (`X-Frame-Options: DENY`). |
| Content-type confusion, referrer leaks | `X-Content-Type-Options: nosniff`, strict referrer policy. |
| Source code copying | The bundle is obfuscated. That's friction, not protection, so nothing important depends on it. |

## What the hosting gives for free

Netlify provides basic DDoS protection and automatic TLS. The static site is served from a CDN, but the three functions run player SQL on the server, which is why they have time and memory limits and rate limits. A web application firewall is an Enterprise feature and isn't on the free plan. I'd rather say so than imply it.

## Known gaps

- No content security policy yet. It could break analytics and the WebAssembly SQL engine, and I want to test it in real browsers first.
- The legacy-score claim can be gamed by a determined person. The cap and rate limit bound the damage.
- The nickname filter is a starter list, so some names will slip through and a few innocent ones may be refused. There is no report button yet.
- No independent security audit. The controls are covered by automated tests, which is not the same thing.

## Secrets policy

No keys, tokens or environment values are committed anywhere, including this repository.
