# UX design notes

This isn't a style guide. It's the list of choices I made for someone who arrives cold, plays on a phone, and gives me about a minute before deciding whether to stay.

## The first minute

A new player has to do three things before they care: understand what this is, write one query, and see it work. Everything on the first screens exists to shorten that path.

| Moment | What the player sees | What I was trying to avoid |
|---|---|---|
| Landing | A one-line promise, a Start button, the five worlds | A sign-up wall, or a long explanation of SQL |
| Level 1 | A story line, one small task, a "peek at the data" button | Making people guess what tables exist |
| First Run | Real rows from a real database | A green tick that proves nothing |
| First win | One line on what the database just did, a clue, coins | A reward screen with no learning in it |

The first level is deliberately tiny: pick two columns from one table. I'd rather someone win in 20 seconds than feel clever in 2 minutes and leave.

## Decisions I'd defend

- **Errors are written for a person.** The database says "no such table: citizen". The game says the table doesn't exist and points at the schema button. A raw error teaches nobody who hasn't already learned SQL.
- **Show the data before asking for a query.** The schema view is one tap away on every level. Most "I'm stuck" moments in SQL are really "I don't know what the columns are called".
- **Boss levels change the mood on purpose.** A warning screen, a visible attempts counter and a coin penalty. Without stakes, a boss is just a longer level.
- **Pace over polish at the moment of success.** Coins fly, the explanation shows, the game moves on. Nobody should have to hunt for the Next button after winning.
- **The daily challenge looks different.** No story, no hints. It should feel like a quick sit-up, not another chapter.

## Mobile

City-level data suggests most of my traffic is from India, and phone-sized screens fill four of the five most common screen sizes.

- Layout drops to one column on very narrow screens and two columns up to about 600 px.
- The editor has a minimum height on phones, because typing SQL in a short box is miserable.
- The Run button is designed to stay reachable so people don't scroll to find it (to confirm on real devices).
- Notches and home indicators are respected with safe-area padding.

**Not verified:** this layout was built from the CSS rules and tested in a simulated browser. It hasn't been checked on real phones or a device lab yet. Treat it as intended behaviour, not confirmed behaviour.

## Accessibility: what I did, and what I haven't

Done:
- Tabs, world cards and level rows work with the keyboard and have proper roles. They started out as mouse-only elements, which I fixed.
- A visible focus ring.
- Dialogs behave as dialogs (the nickname box, clue pop-ups).
- Secondary text contrast was raised from 3.7:1 to 5.2:1 to pass the WCAG AA threshold.
- Animations switch off for people who set "reduce motion".
- Enter saves a nickname.

Not done, or not checked:
- I haven't tested with a screen reader, so I can't claim the game is usable with one.
- Colour alone still carries some meaning (right and wrong feedback also has text, but I haven't audited every state).
- No high-contrast theme and no text-size setting.
- The code editor is a plain text box with no autocomplete, which is a choice for simplicity, but it also means no help for people who find typing hard.

## Known rough edges

1. The "what do I do?" moment on a boss level for someone who skipped the lesson levels.
2. Long result tables on small screens need scrolling, and it isn't obvious that they scroll.
3. There's no way to review a past level's explanation after moving on.
4. The nickname prompt arrives early. I don't yet know if that costs me players. `leaderboard_skip` will show it.

## Evidence so far

Everything above is design reasoning. It isn't proof that the experience works. What I can actually point to:

- **Found by looking at the live site myself:** after the December release I noticed a one-second flash of other text before the game appeared, and a landing page that felt crowded because the intro had grown from two sentences to five. I fixed both in the 22 December release.
- **From GA4 (167 users, 7 May to 19 Dec 2026):** about 11% of users opened the game inside another app's built-in browser, and four of the five most common screen sizes were phones. That supports designing for phones first. It says nothing about whether people understood the first screen.
- **Not done yet:** no moderated usability sessions, and the gameplay events that would show where players stop only started on 20 December.

## How I'd test this properly

Five people who've never seen the game, watched for the first two minutes with no help from me. I'd count how many reach their first correct query, and note every place they hesitate. Analytics tell me where people leave. Watching tells me why.
