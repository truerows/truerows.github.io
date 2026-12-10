---
title: "Form Limiter: Response & Choice Limits: privacy policy"
---

# Form Limiter: Response & Choice Limits: privacy policy

Last updated 2026-12-10. Publisher: TrueRows (truerows@hobbyhack.net). App home page: https://truerows.hobbyhack.net/apps/forms-limiter/

Form Limiter: Response & Choice Limits is a Google Forms add-on that closes a form at a response limit or a date and removes choices once they are full. This policy says exactly what Google user data it accesses, how it uses that data, and what happens to it. In short: it reads and changes only the open form, it collects no personal data, and nothing leaves Google.

## Data the add-on accesses

- **The open form** (Google permission `forms.currentonly`). It reads the form's questions, their choices, the number of responses and the answers given to the multiple choice, dropdown and checkbox questions you set limits on, so it can count how many places are taken. It changes only that form: its choices (a full choice is removed and later restored), whether it is accepting responses, and its closed message. It does not change your responses.
- **Its own sidebar** (Google permission `script.container.ui`), to show its settings inside Google Forms.
- **Triggers on that form** (Google permission `script.scriptapp`). While the rules are on, it installs a trigger that runs when a response is submitted, and a trigger that runs once at the next open or close time you set. They run on Google's servers under your account, so the limits and dates apply when the form is not open in your browser. It uses the permission for nothing else.
- **Nothing else.** It has no access to your other forms, your Google Drive, your spreadsheets, your Gmail, your contacts, your calendar, your email address or your Google profile. It does not read your name or account identity.

## How the data is used

The form's data is used only to apply the limits and schedule you set: to count places taken, to remove or restore choices, and to open or close the form. The data is not used for advertising, profiling, analytics, training machine-learning or AI models, or any purpose other than the limits you asked for.

## Sharing, transfer and sale

None. The add-on makes no network requests and sends no data to TrueRows or to any other server; there is no TrueRows server. No data is shared with, transferred to or sold to anyone. No person at TrueRows can see your form or its responses.

## Storage and protection

The add-on stores only its own settings, inside your form, in Google Apps Script's document properties: your limits, dates and messages, the original text and options of any choice it has removed (so it can put it back), and its last run time. They stay under your Google account's protection and the form's sharing settings. Nothing is stored anywhere else.

How your data is protected:

- **No copy outside Google.** The add-on runs only inside Google Apps Script, on Google's own servers, under your Google account. It has no server of its own, makes no network requests to anyone else, and keeps no database, so your data is never held anywhere TrueRows or anyone else could read it.
- **Encryption.** Your form data and the settings above stay in Google's infrastructure, which encrypts them in transit (HTTPS/TLS) and at rest.
- **Least access.** The add-on asks only for the permissions listed above, and the narrowest one Google offers for the job. It can reach only the form you installed it in, never your other files. It never sees your password, and it holds no sign-in token: Google handles authorization.
- **Access control.** Who can see the data is decided by your Google account and the form's own sharing settings, which the add-on never changes. No person at TrueRows has access to your form or your account.
- **Revoking access.** You can withdraw the add-on's access at any time at https://myaccount.google.com/permissions, or by removing it from Google Forms.
- **Security issues.** If you think something is wrong, email truerows@hobbyhack.net; we answer security reports first.

## Retention and deletion

The settings (your limits, dates and messages, and the saved text of the choices on questions in your rules) stay in the form's document properties until the form is deleted; deleting the form deletes them. Turning off Rules on in the sidebar and pressing Save puts every removed choice back, reopens the form if the add-on closed it, and removes both triggers, but it keeps the settings so you can turn the rules on again. Start over puts every choice back and restarts the count; it keeps the settings too. Taking a question out of your rules deletes the choice text saved for that question. Removing the add-on (Extensions › Add-ons › Manage add-ons) takes it off your menu; we have not confirmed that it deletes the stored settings or the triggers, so turn off Rules on and press Save first. TrueRows holds no copy, so there is nothing for us to delete; if you have a question, email truerows@hobbyhack.net.

## Tracking

No analytics, no advertising, no cookies, no accounts. The only background running is the two triggers described above, which exist only while the rules are on and run on Google's servers.

## Google API Services User Data Policy

Form Limiter: Response & Choice Limits' use and transfer of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

## Changes

If this policy changes, the date above changes. A change that would collect or share data would need a new version of the add-on and would be described here first.

## Terms of use

Form Limiter: Response & Choice Limits is free. It is provided as is, without warranty of any kind. You are responsible for the forms you use it on and for checking that its limits and schedule suit them: Google runs the open and close within about 15 minutes of the time set, and when two people submit in the same second for the last place, Google Forms may accept both. TrueRows is not liable for responses that were accepted or turned away, or for any other loss arising from its use. You may stop using it at any time by removing it from Google Forms. Form Limiter is not made by or affiliated with Google. These terms may change; the date above shows the last change.

Questions: truerows@hobbyhack.net.
