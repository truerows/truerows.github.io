---
title: "Time in Status for Jira: documentation (TrueRows)"
---

# Time in Status: Lead & Cycle Time for Jira

How long does work sit in each status? Time in Status reads each issue's history and shows it in three places.

## On an issue

Open any issue and expand **Time in Status** in the right-hand panel. You see:

- the time spent in each status, and how many times the issue entered it
- **lead time**: from created to the last time it entered a Done-category status (issues that are done now)
- **cycle time**: from the first time it entered an In Progress-category status to that same moment
- the full status history

## Report for any JQL

In a project, open **Time in Status** from the project's top tabs (it may be under **More**). Type any JQL, for example `project = ABC AND resolved >= -30d`, and run it.

- Up to 2,000 issues per report.
- Each issue's time in every status, its lead and cycle time, and the average and median per status.
- **Download CSV** in hours or days.

## Dashboard gadget

On a Jira dashboard, add the **Time in Status** gadget and enter a JQL query in its settings. It shows the average time per status and the average lead and cycle time for those issues.

## Weekdays only

Switch on **Weekdays only** to count Monday to Friday in your own time zone. Weekends are left out of every figure.

## Permissions and privacy

The app runs on Atlassian Forge. It reads Jira as the person viewing it, so it only ever shows issues you can already see. It stores nothing and sends nothing outside Atlassian. Full details: [privacy policy](../../privacy/jira-time-in-status/).

## Support

Email **truerows@hobbyhack.net**. We answer within two business days.
