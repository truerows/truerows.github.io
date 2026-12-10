---
title: "Docs & Slides Translator: Keeps Formatting: privacy policy"
---

# Docs & Slides Translator: Keeps Formatting: privacy policy

Last updated 2026-12-10. Publisher: TrueRows (truerows@hobbyhack.net). App home page: https://truerows.hobbyhack.net/apps/docs-translator/

Docs & Slides Translator: Keeps Formatting is a Google Docs and Google Slides add-on that translates the open document or presentation in place. This policy says exactly what Google user data it accesses, how it uses that data, and what happens to it. In short: it reads and writes only the open file, it collects no personal data, and the text is translated by Google's own translation service and goes nowhere else.

## Data the add-on accesses

- **The open document** (Google permission `documents.currentonly`). It reads the text and formatting of the body, headers, footers, footnotes, tables and tabs (or only the paragraphs you select), and writes the translation back into the same document.
- **The open presentation** (Google permission `presentations.currentonly`). It reads the text and formatting of the slides (or the slides you select), their speaker notes, tables and grouped shapes, and writes the translation back into the same presentation. If you choose a translated copy, it adds a copy of each slide to that presentation.
- **Its own sidebar** (Google permission `script.container.ui`), to show its settings and progress inside Google Docs or Google Slides.
- **Nothing else.** It has no access to your other files, your Google Drive, your Gmail, your contacts, your calendar, your email address or your Google profile. It does not read your name or account identity.

## How the data is used

The file's text is used only to translate it: it is passed to Google's own translation service through Apps Script (LanguageApp), which runs on Google's servers under your Google account, and the result is written back. The text goes to that service and nowhere else. It is not sent to TrueRows or to any other company, and the add-on makes no other network requests. The text is not used for advertising, profiling, analytics, training machine-learning or AI models by TrueRows, or any purpose other than the translation you asked for. Google's own terms apply to its translation service.

## Sharing, transfer and sale

None. The add-on sends no data to TrueRows or to any server other than Google's translation service inside Apps Script; there is no TrueRows server. No data is shared with, transferred to or sold to anyone. No person at TrueRows can see your documents or presentations.

## Storage and protection

The add-on stores only its own settings. Your choices (target and source language, options and your don't-translate list) are kept in Google Apps Script's user properties, in your own Google account, and apply in every file you use it in. While a translation is running, how far it has got (which slides or passages, counts and the options used for that run) is kept in the file's document properties. The translated text itself is kept only in your file. Nothing is stored anywhere else.

How your data is protected:

- **No copy outside Google.** The add-on runs only inside Google Apps Script, on Google's own servers, under your Google account. It has no server of its own, sends text only to Google's own translation service inside Apps Script, and keeps no database, so your data is never held anywhere TrueRows or anyone else could read it.
- **Encryption.** Your document text and the settings above stay in Google's infrastructure, which encrypts them in transit (HTTPS/TLS) and at rest.
- **Least access.** The add-on asks only for the permissions listed above, and the narrowest one Google offers for the job. It can open only the file you are using it in, never your other files. It never sees your password, and it holds no sign-in token: Google handles authorization.
- **Access control.** Who can see the data is decided by your Google account and the file's own sharing settings, which the add-on never changes. No person at TrueRows has access to your file or your account.
- **Revoking access.** You can withdraw the add-on's access at any time at https://myaccount.google.com/permissions, or by removing it from Google Docs and Slides.
- **Security issues.** If you think something is wrong, email truerows@hobbyhack.net; we answer security reports first.

## Retention and deletion

The progress record is removed when the translation finishes or is cancelled. Your language and option choices stay in your account's user properties for the add-on, replaced each time you change them. Removing the add-on (Extensions › Add-ons › Manage add-ons) stops it running (it has no background triggers); we have not confirmed that removing it deletes these stored choices, which hold no text from your files. The translation itself is part of your file; to undo it use File › Version history. TrueRows holds no copy, so there is nothing for us to delete; if you have a question, email truerows@hobbyhack.net.

## Tracking

No analytics, no advertising, no cookies, no accounts, no background running (it installs no triggers and runs only when you use it).

## Google API Services User Data Policy

Docs & Slides Translator: Keeps Formatting's use and transfer of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

## Changes

If this policy changes, the date above changes. A change that would collect or share data would need a new version of the add-on and would be described here first.

## Terms of use

Docs & Slides Translator: Keeps Formatting is free. It is provided as is, without warranty of any kind. Translations come from Google's automatic translation and can be wrong: check anything that matters before you rely on it. Translating in place changes your file; use Google's version history, or the translated-copy option in Slides, to keep the original. Google's daily translation limits apply. TrueRows is not liable for any loss arising from its use. You may stop using it at any time by removing it from Google Docs or Google Slides. It is not made by or affiliated with Google. These terms may change; the date above shows the last change.

Questions: truerows@hobbyhack.net.
