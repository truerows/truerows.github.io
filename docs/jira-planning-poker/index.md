---
title: "Async Planning Poker for Jira: documentation (TrueRows)"
---

# Async Planning Poker for Jira

Estimate the backlog without another meeting. Everyone votes on their own time, votes stay hidden until the reveal, and the agreed estimate is saved to the issue.

## Project page: games

In a project, open **Planning Poker** from the project's top tabs (it may be under **More**).

- **New game:** give it a name, a JQL query (up to 50 issues from this project), a deck, and how the round ends: a deadline, a number of votes (quorum), or by hand. Whichever comes first reveals the votes.
- **Decks:** Fibonacci, modified Fibonacci (½ to 100), powers of 2, hours, T-shirt sizes. Each has `?` and ☕.
- **The board** shows every issue in the game. Pick a card for each one and add a short note if you like. You can change or withdraw your vote until the reveal.
- **Filters:** *Needs my vote* and *Revealed*.
- The person who started the game, or a project admin, is the **facilitator**: they can reveal all, close or delete the game.

## Issue sidebar: one round

Open any issue and expand **Planning Poker** in the right-hand panel. You can vote in every game that includes this issue, or press **Start an estimate round** to estimate just this issue.

## Reveal and save

At the reveal everyone sees every vote and note, with the average, median, range, whether there was consensus, and a suggested card (the card nearest the median; a tie goes to the larger card). The facilitator can then:

- **Save** the estimate to the story point field (*Story point estimate* on team-managed projects, *Story Points* on company-managed ones; you can pick another) or to *Original estimate* for the hours deck;
- add a **comment** with the votes to the issue;
- or **Vote again** for a second round.

## Who sees what

Votes are hidden by the app's server code, not only on the page: before the reveal nobody, the facilitator included, receives anyone else's card or note. You see who has voted and how many. Issues you cannot see in Jira are left out of your view, and only the facilitator sees the game's JQL.

## Permissions and privacy

The app runs on Atlassian Forge and sends nothing outside Atlassian. Every Jira call is made as the person using it, so Jira's permissions decide who can see an issue and who can change its estimate. Games and votes (account id, card, optional note) are kept in Forge storage on Atlassian and deleted with the game. Scopes: read Jira work, write Jira work (only to save the estimate and the optional comment), read user names, and app storage. Full details: [privacy policy](../../privacy/jira-planning-poker/).

## Support

Email **truerows@hobbyhack.net**. We answer within two business days.
