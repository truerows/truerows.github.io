---
title: "Sheet Cleanup: Duplicates, Trim, Split & Merge: privacy policy"
---

# Sheet Cleanup: Duplicates, Trim, Split & Merge: privacy policy

Last updated 2026-12-10. Publisher: TrueRows (truerows@hobbyhack.net). App home page: https://truerows.hobbyhack.net/apps/sheets-cleanup/

Sheet Cleanup: Duplicates, Trim, Split & Merge is a Google Sheets add-on that cleans the data in the spreadsheet you are using. This policy says exactly what Google user data it accesses, how it uses that data, and what happens to it. In short: it reads and changes only the open spreadsheet, it collects no personal data, and nothing leaves your spreadsheet.

## Data the add-on accesses

- **The open spreadsheet's contents** (Google permission `spreadsheets.currentonly`). It reads the range you select, or the sheet's data if you click one cell, so it can find duplicates, clean spaces, change case, split and merge columns, and remove empty rows and columns. It changes that spreadsheet's cell values, row and column layout and cell colours as you ask. If you tick the backup option it adds a copy of the sheet inside the same spreadsheet.
- **Its own sidebar** (Google permission `script.container.ui`), to show its options inside Google Sheets.
- **Nothing else.** It has no access to your other spreadsheets, your Google Drive, your Gmail, your contacts, your calendar, your email address or your Google profile. It does not read your name or account identity.

## How the data is used

The spreadsheet data is used only to carry out the cleanup you ask for. The data is not used for advertising, profiling, analytics, training machine-learning or AI models, or any purpose other than that cleanup.

## Sharing, transfer and sale

None. The add-on makes no network requests and sends no data to TrueRows or to any other server; there is no TrueRows server. No data is shared with, transferred to or sold to anyone. No person at TrueRows can see your spreadsheet.

## Storage and protection

The add-on stores only your last-used options (for each cleanup: its ticked choices, column numbers, a delimiter or separator you typed and a highlight colour; never cell contents) in Google Apps Script's user properties, in your own Google account. Only you can read them, through Sheet Cleanup, and they apply in every spreadsheet you use it in. Nothing is stored anywhere else.

How your data is protected:

- **No copy outside Google.** The add-on runs only inside Google Apps Script, on Google's own servers, under your Google account. It has no server of its own, makes no network requests to anyone else, and keeps no database, so your data is never held anywhere TrueRows or anyone else could read it.
- **Encryption.** Your spreadsheet data and the settings above stay in Google's infrastructure, which encrypts them in transit (HTTPS/TLS) and at rest.
- **Least access.** The add-on asks only for the permissions listed above, and the narrowest one Google offers for the job. It can open only the spreadsheet you are using it in, never your other files. It never sees your password, and it holds no sign-in token: Google handles authorization.
- **Access control.** Who can see the data is decided by your Google account and the spreadsheet's own sharing settings, which the add-on never changes. No person at TrueRows has access to your spreadsheet or your account.
- **Revoking access.** You can withdraw the add-on's access at any time at https://myaccount.google.com/permissions, or by removing it from Google Sheets.
- **Security issues.** If you think something is wrong, email truerows@hobbyhack.net; we answer security reports first.

## Retention and deletion

The options stay in your account's user properties for the add-on, replaced each time you run a cleanup with new choices. Removing the add-on (Extensions › Add-ons › Manage add-ons) stops it running (it has no background triggers); we have not confirmed that removing it deletes these stored options, which hold no cell contents. Deleting a spreadsheet does not remove them. A backup copy, if you made one, stays in your spreadsheet until you delete that sheet. TrueRows holds no copy and cannot see them, so there is nothing for us to delete; if you have a question, email truerows@hobbyhack.net.

## Tracking

No analytics, no advertising, no cookies, no accounts, no background running (it installs no triggers and runs only when you use it).

## Google API Services User Data Policy

Sheet Cleanup: Duplicates, Trim, Split & Merge's use and transfer of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

## Changes

If this policy changes, the date above changes. A change that would collect or share data would need a new version of the add-on and would be described here first.

## Terms of use

Sheet Cleanup: Duplicates, Trim, Split & Merge is free. It is provided as is, without warranty of any kind; tick the backup option, or keep a copy, before changing data you cannot recreate. TrueRows is not liable for any loss arising from its use. You may stop using it at any time by removing it from Google Sheets. It is not made by or affiliated with Google. These terms may change; the date above shows the last change.

Questions: truerows@hobbyhack.net.
