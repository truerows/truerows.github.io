---
title: "Privacy policy: Issue Checklists for Jira (TrueRows)"
---

# Privacy policy: Issue Checklists for Jira (TrueRows)

Last updated 2026-12-04.

Issue Checklists runs entirely on Atlassian's Forge platform.

- **What it reads.** As the person using it: the issue's checklist, its project and issue type, the project's issue types, and whether that person may edit the issue or administer the project. Jira's own permissions decide what it can see. When an issue is created, the app itself asks Jira whether the person who created it may edit it (Jira's user permission search); that person's account id comes from Jira's event and is not stored.
- **What it writes to Jira.** The checklist, kept on the issue as the issue property `truerows-checklist`: each item's text and status, the number of items done and open, and the time of the last change. It does not record who made a change. Changes are written as the person making them. When an issue is created in a project that has a template for that issue type, the app itself writes the template's items onto the new issue, after checking with Jira that the person who created the issue may edit it.
- **What it stores.** In Atlassian's Forge storage for your site: each project's checklist templates (name, items, issue types and the time it was saved). It does not record who saved it. Deleting a template deletes it from storage. Checklists stay on their issues until someone changes them or the issue is deleted.
- **Personal data.** The app stores no personal data: no names, email addresses or account ids. (Versions before 2026-12-04 recorded the account id of the last person to change a checklist or template; it is removed the next time that checklist changes or the templates are opened.)
- **What leaves Atlassian.** Nothing. The app has no external network permissions. TrueRows cannot see your data.
- **Analytics.** None.

Questions: truerows@hobbyhack.net.
