---
title: "Sheet Cleanup: Duplicates, Trim, Split & Merge"
layout: app
---

# Sheet Cleanup: Duplicates, Trim, Split & Merge

Sheet Cleanup: Duplicates, Trim, Split & Merge is a free Google Sheets™ add-on by TrueRows. Its purpose is simple: it tidies the data in your spreadsheet from one sidebar, by removing duplicate rows, cleaning spaces, changing case, splitting and merging columns, and removing empty rows and columns.

## What it is for

You have a messy list: a contact export, survey responses, a pasted web table, a CSV with stray spaces. Sheet Cleanup fixes it in place:

- **Remove duplicates** by any combination of columns, keeping the first or the last row of each group, and deleting the others, highlighting them in a colour you pick, or clearing them. Matching can ignore upper and lower case and extra spaces.
- **Clean spaces:** trim the start and end, collapse repeated spaces, turn non-breaking and other Unicode spaces into normal ones, and remove zero-width characters.
- **Change case:** UPPER, lower, Title Case or Sentence case.
- **Split a column** by comma, semicolon, space, tab, new line or any characters you type, and **merge columns** with a separator you choose.
- **Remove empty rows and columns.**

Formulas are never overwritten, text such as ZIP codes and IDs stays text, and every run tells you what it changed. You can also make a backup copy of the sheet, inside the same spreadsheet, before anything changes.

![Finding duplicate rows](screenshot-1-duplicates.png)

![Cleaning spaces](screenshot-2-spaces.png)

![Splitting a column](screenshot-3-split.png)

## How to use it

1. Open your spreadsheet, then **Extensions › Sheet Cleanup: Duplicates, Trim, Split & Merge › Open Sheet Cleanup**.
2. Select the range, or click one cell to use the whole sheet.
3. Open the section you want, set its options and press **Run**.

## What it accesses, and why

The add-on asks Google for two permissions and nothing else:

- **See, edit, create and delete only the spreadsheet it is used in** (`spreadsheets.currentonly`): to read the range you select and change that spreadsheet's cells, rows, columns and cell colours as you ask. It cannot open your other spreadsheets, your Drive, your email or your profile.
- **Display and run third-party web content in prompts and sidebars inside Google applications** (`script.container.ui`): to show its own sidebar inside Google Sheets.

It makes no network requests. No data from your spreadsheet is sent to TrueRows or to anyone else, and there is no TrueRows server. Your spreadsheet data is used only for the cleanup you ask for.

## Privacy, terms and contact

- [Privacy policy](/privacy/sheets-cleanup/)
- [Terms of use](/privacy/sheets-cleanup/#terms-of-use)
- Support: truerows@hobbyhack.net

Google Sheets™ is a trademark of Google LLC. Sheet Cleanup: Duplicates, Trim, Split & Merge is made by TrueRows and is not affiliated with Google.
