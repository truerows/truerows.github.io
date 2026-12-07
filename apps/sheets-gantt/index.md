---
title: "Gantt Chart from Sheet Rows"
layout: app
---

# Gantt Chart from Sheet Rows

Gantt Chart from Sheet Rows is a free Google Sheets™ add-on by TrueRows. Its purpose is simple: it turns a list of project tasks in your spreadsheet into a Gantt chart, so you can see a project's schedule, dependencies and progress at a glance.

## What it is for

You keep a project plan as rows in Google Sheets: one row per task, with a start date and an end date or a length in days. Gantt Chart from Sheet Rows draws that plan as a Gantt chart, two ways:

- **A Gantt tab in the same spreadsheet**, drawn with cell colours: bars by group, the done part darker, summary bars, milestones as diamonds, weekends shaded and today marked. Anyone the spreadsheet is shared with can see, print and export it.
- **A chart window** with day, week and month zoom, dependency arrows, a today line and hover details. You can download the chart as an SVG or PNG image; the file is made in your browser.

It handles up to 5 levels of tasks (a Level column or WBS ids like 1.2.3), dependencies by id, row number or task name, and optional skipping of weekends. Rows it cannot use are listed with the row number and the reason; nothing is silently dropped.

![The Gantt tab the add-on writes](screenshot-1-sheet.png)

![The chart window](screenshot-2-chart.png)

![The settings sidebar](screenshot-3-sidebar.png)

## How to use it

1. Put your tasks in rows with a Task column and a Start column (an End date or a Duration is optional).
2. Open **Extensions › Gantt Chart from Sheet Rows › Settings sidebar**.
3. Check the columns it matched, then press **Build Gantt sheet** or **Open chart**.

## What it accesses, and why

The add-on asks Google for two permissions and nothing else:

- **See, edit, create and delete only the spreadsheet it is used in** (`spreadsheets.currentonly`): to read your task rows and to write the one Gantt tab it makes. It cannot open your other spreadsheets, your Drive, your email or your profile.
- **Display and run third-party web content in prompts and sidebars inside Google applications** (`script.container.ui`): to show its own settings sidebar and chart window inside Google Sheets.

It makes no network requests. No data from your spreadsheet is sent to TrueRows or to anyone else, and there is no TrueRows server. Your spreadsheet data is used only to draw your project's Gantt chart.

## Privacy, terms and contact

- [Privacy policy](/privacy/sheets-gantt/)
- [Terms of use](/privacy/sheets-gantt/#terms-of-use)
- Support: truerows@hobbyhack.net

Google Sheets™ is a trademark of Google LLC. Gantt Chart from Sheet Rows is made by TrueRows and is not affiliated with Google.
