---
title: "Privacy policy: Async Planning Poker for Jira (TrueRows)"
---

# Privacy policy: Async Planning Poker for Jira (TrueRows)

Last updated 2026-12-04.

Async Planning Poker runs entirely on Atlassian's Forge platform.

- **What it reads.** As the person using it: the project, the issues in a game (key, summary, status, type and the current estimate), the site's list of fields (to find the story point field), and the display names of people who voted. Jira's own permissions decide what it can see.
- **What it writes to Jira.** Only when a facilitator presses Save: the agreed estimate in the chosen field, and, if the game asks for it, a comment with the votes. Both are written as that person.
- **What it stores.** In Atlassian's Forge storage for your site: each game (its name, project, the issues in it, deck, deadline and field, and the Atlassian account id of the person who started it) and each vote (the voter's Atlassian account id, the card, an optional note of up to 300 characters, and the time). Deleting a game deletes its votes. Display names are not stored. When a game's estimate is saved, the account id of the person who saved it is kept with that issue's result.
- **Closed accounts.** Once a week the app reports the account ids it stores to Atlassian, as Atlassian requires of every app that stores personal data. For any account Atlassian reports as closed, the app deletes that person's votes and notes and removes their account id from the games they started and the results they saved.
- **Who sees votes.** Before a round is revealed, nobody sees anyone else's card or note, only who has voted. After the reveal, everyone who can see the issue sees the votes.
- **What leaves Atlassian.** Nothing. The app has no external network permissions; the weekly report goes only to Atlassian, and carries account ids and dates, nothing else. TrueRows cannot see your data.
- **Analytics.** None.

Questions: truerows@hobbyhack.net.
