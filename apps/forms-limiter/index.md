---
title: "Form Limiter: Response & Choice Limits"
layout: app
---

# Form Limiter: Response & Choice Limits

Form Limiter: Response & Choice Limits is a free Google Forms™ add-on by TrueRows. Its purpose is simple: it closes a form for you at a response limit or a date and time, and removes a choice once it is full, so two people never book the same slot.

## What it is for

You run a sign-up form: conference slots, workshop places, volunteer shifts, tickets, a potluck list. Form Limiter keeps it from taking more than you can fit:

- **A response limit.** The form closes after the number of responses you set, and the next person sees your own "closed" message instead of the form.
- **Choice limits.** Give every choice of a multiple choice, dropdown or checkbox question a limit, or set one limit per choice. A full choice disappears from the form, and you can show "10am (3 left)" next to the others.
- **A schedule.** Open the form at one date and time and close it at another. This runs on Google's servers, so you can close the tab.
- **Start over.** Count from zero again for the next event. Every choice comes back and your responses are kept.

If you close the form by hand, Form Limiter never reopens it.

![Choices with places left](screenshot-1-slots.png)

![Setting a response limit and choice limits](screenshot-2-limit.png)

![Opening and closing the form on a schedule](screenshot-3-schedule.png)

## How to use it

1. Open your form, then **Extensions › Form Limiter: Response & Choice Limits › Set limits and schedule**.
2. Set a response limit, open and close times, or limits on choices.
3. Turn **Rules on** and press **Save**. Form Limiter does the rest.

## What it accesses, and why

The add-on asks Google for three permissions and nothing else:

- **See, edit, create and delete only the form it is used in** (`forms.currentonly`): to read that form's questions, choices and response count, and to change only that form's choices, its open or closed state and its closed message. It cannot open your other forms, your Drive, your spreadsheets, your email or your profile.
- **Display and run third-party web content in prompts and sidebars inside Google applications** (`script.container.ui`): to show its own settings sidebar inside Google Forms.
- **Allow this application to run when you are not present** (`script.scriptapp`): to install, on that one form, a trigger that runs when a response is submitted and a trigger that runs at the open or close time you set, so the limits and dates apply with the tab closed. The triggers run on Google's servers.

It makes no network requests. No data from your form is sent to TrueRows or to anyone else, and there is no TrueRows server. Your form's data is used only to apply the limits and schedule you set.

## Privacy, terms and contact

- [Privacy policy](/privacy/forms-limiter/)
- [Terms of use](/privacy/forms-limiter/#terms-of-use)
- Support: truerows@hobbyhack.net

Google Forms™ is a trademark of Google LLC. Form Limiter: Response & Choice Limits is made by TrueRows and is not affiliated with Google.
