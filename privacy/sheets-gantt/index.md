---
title: "Gantt Chart from Sheet Rows: privacy policy"
---

# Gantt Chart from Sheet Rows: privacy policy

Last updated 2026-12-10. Publisher: TrueRows (truerows@hobbyhack.net). App home page: https://truerows.hobbyhack.net/apps/sheets-gantt/

Gantt Chart from Sheet Rows is a Google Sheets add-on that draws a Gantt chart from task rows in the spreadsheet you are using. This policy says exactly what Google user data it accesses, how it uses that data, and what happens to it. In short: it reads and writes only the open spreadsheet, it collects no personal data, and nothing leaves your spreadsheet.

## Data the add-on accesses

- **The open spreadsheet's contents** (Google permission `spreadsheets.currentonly`). It reads the sheet you choose in its sidebar: the header row and the task rows (task names, dates, durations, progress, dependencies, groups, owners, ids and levels, as you entered them). It writes one new tab in the same spreadsheet, named `Gantt - <your sheet>`, and rebuilds only that tab when you ask. It does not change your source sheet.
- **Its own sidebar and chart window** (Google permission `script.container.ui`), to show its settings and the chart inside Google Sheets.
- **Nothing else.** It has no access to your other spreadsheets, your Google Drive, your Gmail, your contacts, your calendar, your email address or your Google profile. It does not read your name or account identity.

## How the data is used

The spreadsheet data is used only to draw your Gantt chart: to work out each task's bar, dependencies and summary rows, to write the Gantt tab, and to draw the chart window. The chart is drawn in your browser. Downloading it as SVG or PNG happens in your browser; the file goes only to your computer.

The data is not used for advertising, profiling, analytics, training machine-learning or AI models, or any purpose other than the chart you asked for.

## Sharing, transfer and sale

None. The add-on makes no network requests and sends no data to TrueRows or to any other server; there is no TrueRows server. No data is shared with, transferred to or sold to anyone. No person at TrueRows can see your spreadsheet.

## Storage and protection

The add-on stores only its own settings (the columns and options you last chose, and the id of the Gantt tab it made), inside your spreadsheet, in Google Apps Script's document properties. They stay under your Google account's protection and the spreadsheet's sharing settings. Nothing is stored anywhere else.

How your data is protected:

- **No copy outside Google.** The add-on runs only inside Google Apps Script, on Google's own servers, under your Google account. It has no server of its own, makes no network requests to anyone else, and keeps no database, so your data is never held anywhere TrueRows or anyone else could read it.
- **Encryption.** Your spreadsheet data and the settings above stay in Google's infrastructure, which encrypts them in transit (HTTPS/TLS) and at rest.
- **Least access.** The add-on asks only for the permissions listed above, and the narrowest one Google offers for the job. It can open only the spreadsheet you are using it in (`spreadsheets.currentonly`), never your other files. It never sees your password, and it holds no sign-in token: Google handles authorization.
- **Access control.** Who can see the data is decided by your Google account and the spreadsheet's own sharing settings, which the add-on never changes. No person at TrueRows has access to your spreadsheet or your account.
- **Revoking access.** You can withdraw the add-on's access at any time at https://myaccount.google.com/permissions, or by removing it from Google Sheets.
- **Security issues.** If you think something is wrong, email truerows@hobbyhack.net; we answer security reports first.

## Retention and deletion

The Gantt tab and the stored settings stay in your spreadsheet until you remove them. To delete them: delete the Gantt tab, and remove the add-on (Extensions › Add-ons › Manage add-ons), or delete the spreadsheet. TrueRows holds no copy, so there is nothing for us to delete; if you have a question, email truerows@hobbyhack.net.

## Tracking

No analytics, no advertising, no cookies, no accounts, no background running (it installs no triggers and runs only when you use it).

## Google API Services User Data Policy

Gantt Chart from Sheet Rows' use and transfer of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

## Changes

If this policy changes, the date above changes. A change that would collect or share data would need a new version of the add-on and would be described here first.

## Terms of use

Gantt Chart from Sheet Rows is free. It is provided as is, without warranty of any kind; check the chart against your data before you rely on it. TrueRows is not liable for any loss arising from its use. You may stop using it at any time by removing it from Google Sheets. Gantt Chart from Sheet Rows is not made by or affiliated with Google. These terms may change; the date above shows the last change.

Questions: truerows@hobbyhack.net.
