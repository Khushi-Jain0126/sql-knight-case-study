# Privacy

Plain-language summary of what SQL Knight collects. This isn't legal advice.

## What goes where

| Where | What | Why |
|---|---|---|
| Your browser (local storage) | Progress, coins, streak, a first-visit traffic source, your nickname token if you register | So you can continue where you left off |
| My server (Netlify functions) | When you solve a level, the query you wrote is sent here to be checked. It is run once against the level's data and then discarded. The database keeps only which levels you've solved, not the query text | So scores on the leaderboard are earned |
| My database (Supabase) | Nickname, coins, levels solved, streak, last active day, a hash of your token, a salted hash of your network address, when you registered | The leaderboard, nickname ownership and abuse limits |
| Google Analytics 4 | Usage events: which level, whether a run was right, wrong or an SQL error, hints used, how long the tab was open on a level, traffic source. GA4 sets a cookie with a random ID | To learn where players get stuck |

The leaderboard and GA4 are separate systems. I don't link a GA4 visitor to a nickname, and I couldn't do it from the data I send.

## What it doesn't collect

- No email, password or real name. There's no sign-up.
- No SQL text typed by players goes to analytics, and the server doesn't store it.
- No nickname goes to analytics.
- Your network address is never stored in readable form.

## Honest limits

- A hash of a network address or token is **pseudonymous, not anonymous**. It can't be read back, but it could be matched if someone already had the same address.
- GA4's visitor IDs are random but persistent in your browser, so GA4 data is pseudonymous too.
- Error reports to GA4 carry a short browser error message, capped at 100 characters. They come from the browser's own error text, not from what you typed, but I haven't proven that no error text could ever include input.
- My host (Netlify) keeps its own standard server logs, which I don't control. My code logs only error messages, never queries.

## Cookies and consent

GA4 sets cookies and the game doesn't show a cookie banner today. I haven't done a formal review against any country's privacy law, so treat this page as a plain description of what happens, not a compliance statement.

## How long it's kept

- **Leaderboard entries** stay until someone asks me to remove them. I haven't built automatic deletion.
- **GA4 events** are kept for whatever retention period the property is set to (GA4 allows up to 14 months).
- **Browser data** stays until you clear it or reset progress in the game.

## Your choices

- Play without a nickname. You won't appear on the leaderboard.
- Reset progress in the game. This clears your browser data for the game.
- Block analytics with a content blocker. The game works the same. This was tested.
- To have a leaderboard entry removed, contact me through the README.

## Notes

Google Analytics sets its own cookies. The nickname you choose is public on the leaderboard, so don't use your real name.
