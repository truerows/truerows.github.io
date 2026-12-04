---
title: "Async Planning Poker for Jira: documentation (TrueRows)"
---

# Async Planning Poker for Jira

Estimate the backlog without another meeting. Everyone votes on their own time, votes stay hidden until the reveal, and the agreed estimate is saved to the issue.

## Project page: games

In a project, open **Planning Poker** from the project's top tabs (it may be under **More**).

- **New game:** give it a name, a JQL query in this project (up to 50 issues), a deck, and when to reveal: a deadline, a number of votes (quorum), or by hand. Whichever comes first reveals the round.
- **Decks:** Fibonacci, modified Fibonacci (½ to 100), powers of 2, hours, and T-shirt sizes, each with `?` and ☕.
- **The board** lists every issue in the game. Pick a card for each and add a short note if you like. You can change your vote until the reveal. Filters: **Needs my vote** and **Revealed**.
- The page refreshes every 20 seconds while it is open.

## Issue sidebar: one issue

Open any issue and expand **Planning Poker** in the right-hand panel. You see this issue's round in every game it is in, and you can vote there. **Start an estimate round** starts a round for just this issue.

## Reveal and save

At the reveal every vote and note appears, with the average, median, range, whether the team agrees, and a suggested card (the card nearest the median; a tie goes to the larger card).

The facilitator then:

- **saves the estimate** to the story point field (Story point estimate in team-managed projects, Story Points in company-managed ones; you can pick another), or to Original estimate for the hours deck,
- optionally adds a **comment** to the issue listing the votes,
- or presses **Vote again** for a second round.

## Who is the facilitator

The person who started the game, or a project admin. Only the facilitator can reveal early, close or delete a game, and save the estimate.

## Who sees what

Votes are hidden on the server, not only on the page: before the reveal nobody, the facilitator included, receives anyone else's card or note. Everyone sees who has voted. Issues you cannot see in Jira are left out of your view, and the game's JQL is shown only to the facilitator.

## Permissions and privacy

The app runs on Atlassian Forge and makes every Jira call as the person using it, so Jira's own permissions decide who can see an issue and who can change its estimate. Games and votes (account ids, cards, notes of up to 300 characters) are kept in Forge storage on Atlassian and deleted with the game. Once a week the app reports the account ids it stores to Atlassian, as Atlassian requires, and deletes the votes and account ids of anyone whose account Atlassian reports as closed. Nothing is sent outside Atlassian. Full details: [privacy policy](../../privacy/jira-planning-poker/).

## Support

Email **truerows@hobbyhack.net**. We answer within two business days.
