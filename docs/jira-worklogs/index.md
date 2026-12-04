---
title: "Worklog Reports for Jira: documentation (TrueRows)"
---

# Worklog Reports: Timesheets & Pivot

Timesheets from the worklogs your team already logs in Jira. Worklog Reports is a report, not a time tracker: it reads worklogs and never changes anything.

## Report page

Open **Apps > Worklog Reports** for the whole site, or **Worklog Reports** from a project's top tabs (it may be under **More**) for that project only.

- **Period:** this week, last week, this month, last month, the last 30 days, or any dates up to 366 days.
- **Filter:** any JQL, for example `project = ABC AND labels = billable`. Leave it empty for every issue you can see.
- **Person:** everyone, or one person.
- **Rows:** person, project, issue, or person and issue.
- **Columns:** day, week, month, or total only. Weeks start on Monday; weekends are shaded.
- Row and column totals, and the list of worklogs with their comments underneath.
- **Download CSV** of the table, or of every worklog. Hours have two decimals.

## Dashboard gadget

On a Jira dashboard, add the **Worklog Reports** gadget. In its settings, pick a period, a JQL filter, rows and columns. The gadget then shows those hours every time the dashboard opens.

## How hours are counted

A worklog counts on the day it was **started**, in your own time zone, the same way Jira's own timesheets count it. People are told apart by their Atlassian account, so two people with the same name stay separate. A CSV cell that starts with `=`, `+`, `-` or `@` gets a leading `'`, so a comment cannot run as a spreadsheet formula.

## Permissions and privacy

The app runs on Atlassian Forge with one scope, `read:jira-work`. It reads Jira as the person viewing it, so it only shows issues and worklogs you can already see. It stores nothing on our side and sends nothing outside Atlassian. Your report settings are kept in your browser; a gadget's settings are kept in Jira's dashboard. Full details: [privacy policy](../../privacy/jira-worklogs/).

## Support

Email **truerows@hobbyhack.net**. We answer within two business days.
