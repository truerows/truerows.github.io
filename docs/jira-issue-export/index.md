---
title: "Issue Export: Excel, CSV & PDF for Jira: documentation (TrueRows)"
---

# Issue Export: Excel, CSV & PDF

Export the issues of any JQL query or saved filter to a real Excel workbook, a CSV file or a PDF table, with the columns you pick, in your order.

## Where to find it

- **Apps > Issue Export** in Jira's sidebar: export from any project you can see.
- **In a project:** open **Issue Export** from the project's top tabs (it may be under **More**). The query starts as that project's issues.

## The query

Paste any JQL, for example from Jira's search. For a saved filter, use `filter = 10001` with the filter's id. Right under the query the page shows an approximate count of matching issues, and below the form a preview of the first 20 rows as they will be exported. The preview follows the query and the columns as you change them; Ctrl+Enter or **Refresh preview** updates it at once. If Jira rejects the query, its message is shown. Note that Jira answers a query with a misspelled field name with no issues rather than an error, so an empty preview usually means a typo.

## Columns

Any field Jira can show in a list, system or custom: summary, status, assignee, dates, sprint, story points, components, versions, links, sub-tasks, cascading selects and time tracking. Add a column with the search box and the list beside it, reorder with the ↑ and ↓ buttons, remove with ✕. **Default columns** puts back the starting set. Your columns, query and format are remembered in your browser.

What a cell holds:

- Dates and date-times are real dates in Excel, shown in your own time zone.
- Numbers are numbers. Time tracking fields are hours with two decimals, and the header says "(h)".
- People, options, versions, components and sprints are their names, joined with "; ".
- Links read like "blocks OPS-4"; sub-tasks are their keys; votes, watchers and comments are counts.
- Rich text (descriptions, environment) becomes plain text with its line breaks.

## Formats

- **Excel (XLSX):** an Issues sheet with a frozen, filterable header and keys that link back to Jira, and an About sheet with the site, the query, the export time and the issue count. Up to 10,000 issues per file.
- **CSV:** UTF-8, separated by comma, semicolon or tab. A text cell that starts with `=`, `+`, `-` or `@` gets a leading `'` so a spreadsheet cannot run it as a formula. Up to 10,000 issues per file.
- **PDF:** a table in A4, Letter or A3, portrait or landscape, in Latin, Greek or Cyrillic text. Up to 2,000 issues; cells are cut at 300 characters. Characters the PDF font cannot draw (CJK, emoji and some other scripts) are left out, and the page tells you how many; Excel and CSV keep them.

Past a limit the file holds the first issues and the page asks you to narrow the query.

## Permissions and privacy

The app runs on Atlassian Forge with one scope, `read:jira-work`. Every Jira call is made as you, so you can only export issues you can already see. The file is built in your browser and downloaded straight to your computer. The app stores nothing and sends nothing outside Atlassian. Full details: [privacy policy](../../privacy/jira-issue-export/).

## Support

Email **truerows@hobbyhack.net**. We answer within two business days.
