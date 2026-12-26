# Changelog

Product-level changes, newest first. Only what I can state accurately is listed. Releases are named by date, because I haven't used version numbers or GitHub tags. When I start tagging releases I'll add them (for example 1.0.0). Where I didn't record a date, I say so.

## 22 December 2026
*Why: I noticed these on the live site myself. A flash of other text appeared for a second before the game loaded, and the landing page felt crowded. Test mode exists because my own testing was adding noise to a data set of fewer than 200 users.*
- Loading cover removes the flash of page text before the game draws
- Shorter landing copy
- Test mode: `?internal=1` records nothing to Google Analytics or the leaderboard from that browser
- One more automated test (438 in total)

## 20 December 2026
*Why: the browser could previously send any score it liked, and a leaderboard nobody can trust isn't worth having, so I moved the decision to the server. The daily challenge didn't count toward a streak and the 7-day cap felt arbitrary. Until now GA4 could tell me who visited but not what they did in the game.*
### Trust and fairness
- Server-verified scores: answers are re-run on the server, and the leaderboard table is locked so only the server writes to it
- Unique nicknames owned by a secret token; a nickname policy for new names (abuse, impersonation, look-alike letters)
- Memory and time limits on answer checking (the memory cap was found in a code review)
- Per-player rate limit and a daily cap on registrations per network address
- A one-time, capped claim for leaderboard scores from before accounts existed
- Editor length limit so a long query can't stall leaderboard sync
- Replaying a beaten boss no longer costs coins
- Support for Supabase's new secret keys
### Streaks
- The daily challenge counts toward a streak, there is no 7-day cap, and best streak and total days practised are tracked. Old saves keep their streak
### Analytics
- 26 custom events and a user property, `d1_levels_solved`. Before this release the game sent only GA4's automatic events
- `active_seconds` on level events; `daily_challenge_complete` fires only when the reward is paid
- Error watchdog event (`js_error`) and in-app self-test event (`selftest_run`)
- A flag to tag my own visits as internal traffic in GA4 (full blocking arrived on 22 December)
- Analytics baseline in this repo covers 7 May to 19 December 2026, before this release
### Tests
- Automated tests went from 388 to 437

## Other changes from the same period (exact dates not recorded)
- Daily challenge resets at local midnight, not UTC
- Search-focused page title, description and keywords; new FAQ entries; generated `sitemap.xml`, `llms.txt` and `llms-full.txt`
- Security headers: no framing, strict referrer policy, content-type sniffing off; a short cache on the game bundle
- Measurement framework documents: North Star, questions by stage, retention and cohort how-to, and a gap check of the tracking plan

## August 2026
### Relaunch (11 to 13 August)
- A much improved build, then a single `index.html`, replaced the first version that had been live since May

## Before August 2026
- The first version of the game with a global leaderboard that trusted scores sent by the browser, and only GA4's automatic tracking

The exact dates of the other changes weren't recorded; the commit history in the private source repository has them.
