# Decision log

Short records of the choices that shaped the product, in the style of lightweight architecture decision records. Each one says what I picked, what else I considered, and what would make me change my mind.

## D1. Run SQL in the browser, not on a server
- **Chosen:** SQLite compiled to WebAssembly (sql.js).
- **Considered:** A hosted database that runs player queries.
- **Why:** No query server to pay for, scale or defend, and instant feedback.
- **Cost:** The first visit downloads the engine, and answers can't be hidden in the browser.
- **Revisit if:** Players need a database engine SQLite can't imitate.

## D2. No sign-up
- **Chosen:** Play immediately. Nickname is optional and only for the leaderboard.
- **Why:** Every step before the first win loses people (a hypothesis I'm testing).
- **Cost:** Progress lives in the browser and can be lost.
- **Revisit if:** Cross-device progress becomes the top request.

## D3. The server verifies scores
- **Chosen:** The browser sends queries, and the server re-runs them and credits coins.
- **Considered:** Trusting a score sent by the browser with range checks, which is how the first version worked.
- **Why:** A leaderboard that anyone can edit isn't a leaderboard.
- **Cost:** More backend code and tests, and some server time per submission.

## D4. Token-owned, unique nicknames
- **Chosen:** A secret token per nickname, stored as a hash.
- **Why:** Stops impersonation without needing email or passwords.
- **Cost:** Lose the token (clear the browser), lose the name.

## D5. Why there's no code in this repository
- **Chosen:** A public repo of documentation, with source in a private repo.
- **Why:** The level text and reference paths are the product's content, and I don't want them copied wholesale. Scores no longer depend on secrecy, but the content is still my work.
- **Cost:** Readers can't inspect the code. This repository exists to show the thinking, and I'll walk through the code in a conversation.

## D6. Vanilla JavaScript, no framework
- **Why:** One page, small state, fast load. A framework would add more than it saves at this size.
- **Revisit if:** The UI grows to many independent screens or a team joins.

## D7. Validate results, not SQL text
- **Why:** Many correct queries exist. Checking the rows accepts them all and teaches the concept, not one phrasing.
- **Cost:** A query can pass by accident on a thin dataset, which is why the daily challenge uses two datasets.

## D8. Daily challenge on local time
- **Chosen:** Reset at the player's local midnight.
- **Why:** Most players are in India, where a UTC reset lands at 5:30 am.

## D9. Plan measurement before launch (the lesson)
- **What happened:** I launched with only automatic analytics, and lost the earliest months of gameplay data.
- **Now:** Events are defined before a feature ships. See [DATA_DICTIONARY.md](DATA_DICTIONARY.md).

## D10. No content security policy yet
- **Why:** It could break analytics and the WebAssembly engine, and I can't test every browser. I added the cheap headers instead.
- **Revisit if:** I can test it across browsers before shipping.
