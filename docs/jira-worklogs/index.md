---
title: "Worklog Reports for Jira: documentation (TrueRows)"
---

# Worklog Reports: Timesheets & Pivot

Worklog Reports turns the time your team already logs in Jira into timesheets. It is a report, not a time tracker: it reads worklogs and never changes anything.

## Report page

Open **Apps → Worklog Reports** for the whole site, or **Worklog Reports** in a project's top tabs (it may be under **More**) for a report already filtered to that project.

- **Period**: this week, last week, this month, last month, the last 30 days, or any dates up to 366 days.
- **Filter**: any JQL, for example `project = ABC AND labels = billable`.
- **Rows**: person, project, issue, or person and issue.
- **Columns**: day, week, month, or total only. Weeks start on Monday; weekends are shaded.
- **Person**: everyone, or one person.
- Row and column totals, and the list of worklogs underneath with each comment.

## Dashboard gadget

On a Jira dashboard, add the **Worklog Reports** gadget. In its settings choose the period, the filter, the rows and the columns. It shows the same table on your dashboard.

## CSV export

**Download CSV** gives the table as you see it, or every worklog in the report (person, issue, start, hours, comment). Hours have two decimals. A cell that begins with `=`, `+`, `-` or `@` is prefixed with `'`, so it cannot run as a spreadsheet formula.

## How hours are counted

A worklog counts on the day it was **started**, in your browser's time zone, as Jira's own timesheets do. People are told apart by their Atlassian account, so two people with the same name stay separate.

## Permissions and privacy

The app runs on Atlassian Forge and asks for one permission, `read:jira-work`. It reads Jira as the person viewing it, so it only ever shows issues and worklogs you can already see. It stores nothing and sends nothing outside Atlassian. Your report settings stay in your browser; a gadget's settings stay in Jira's gadget configuration. Full details: [privacy policy](../../privacy/jira-worklogs/).

## Support

Email **truerows@hobbyhack.net**. We answer within two business days.
