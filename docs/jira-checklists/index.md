---
title: "Issue Checklists for Jira: documentation (TrueRows)"
---

# Issue Checklists for Jira

A checklist on every Jira issue, for a Definition of done, acceptance criteria, QA steps or a release list. Admins can keep templates per project, you can search checklist progress with JQL, and a workflow validator can block a transition while items are open.

## Where to find it

- **On the issue:** the **Checklist** panel. Forge panels are added from the issue's **Apps** menu the first time; the **Checklist** entry in the issue's side panel is always there.
- **Templates:** **Project settings > Apps > Checklist templates**.
- **Workflow:** the validator **Checklist is complete**, when you edit a transition's rules.

## The checklist on an issue

- Tick an item to mark it done. Mark an item **not applicable** and it counts as finished.
- Click an item's text to edit it. Move items up or down, or delete them.
- Headings group items. The add box takes one line or a pasted block of many lines: `## ` or `# ` starts a heading, `[x]` marks an item done, `[-]` or `[n/a]` marks it not applicable, and a leading `- `, `* `, `1. ` or `[ ]` is removed.
- **Edit as text** shows the whole list in that form and saves it back. Lines whose text did not change keep their items.
- **Hide finished** hides done and not applicable items.
- Progress shows at the top, for example `3 of 7 done`, with a bar and a percentage.
- You can change a checklist if Jira lets you edit the issue. Otherwise the list is read-only.
- If someone else changes the list while you edit it as text, the save is refused and your text stays on the page so you can save again on purpose.

## Templates by issue type

Project admins (people with the Administer Projects permission) make, edit and delete templates on the **Checklist templates** page, and mark each for any number of issue types. Everyone else sees the list read-only.

- A new issue gets every template marked for its issue type, in name order, unless it already has a checklist (for example a clone).
- On an issue, **Add template** adds a template's items by hand. Anyone who can edit the issue can do this.
- On an issue, project admins can use **Save as template**, optionally as the default for the issue's type.

## Search with JQL

The checklist is indexed under these fields:

- `checklistTotal`: number of items
- `checklistDone`: items done
- `checklistSkipped`: items marked not applicable
- `checklistOpen`: items not yet done or skipped
- `checklistComplete`: `yes` when there is at least one item and none is open, otherwise `no`

For example, `checklistOpen > 0` finds issues with unfinished items, and `checklistComplete = yes` finds finished lists. Headings are not counted.

## Workflow validator

Add **Checklist is complete** as a validator on a transition. While the issue has open items, the transition is refused with the message "Finish or mark as not applicable every checklist item before moving this issue." Issues with no checklist pass.

## Limits

- 100 items per issue and 300 characters per item.
- The stored checklist must stay under 30,000 bytes (Jira's limit for an issue property is 32,768).
- 50 templates per project; template names up to 60 characters.
- Two changes saved at the very same instant can lose one, because Jira has no compare-and-set for issue properties.
- Not included: several separate checklists on one issue, assignees or due dates on items, notifications, custom item statuses, progress on board cards, Jira Automation actions, templates shared across projects, and a history of checklist edits.

## Permissions and privacy

The app runs on Atlassian Forge, on Atlassian's infrastructure, with no external network access. It asks for three scopes:

- `read:jira-work`: read the issue's checklist, its project and issue type, the project's issue types, and whether you may edit the issue or administer the project. Made as you.
- `write:jira-work`: save the checklist when you change it, as you. Also, when an issue is created, the app itself writes the project's default template onto it.
- `storage:app`: keep each project's templates in Forge storage on your Atlassian site.

The checklist is stored on the issue as the issue property `truerows-checklist` (item text and status, counts, and the time of the last change). Templates are in Forge storage (name, items, issue types, time saved). The app stores no names, email addresses or account ids, and nothing leaves Atlassian. Full details: [privacy policy](../../privacy/jira-checklists/).

## Support

Email **truerows@hobbyhack.net**. We answer within two business days.
