# Grant Desk privacy statement

Last checked: 27 November 2026, against build 3.32.0 (owners and mentions added in P3-S9).

Grant Desk is an app for Jira. It helps a grants team track funding applications. This page explains, in plain words, what it keeps, where, who can see it and how to remove it.

## The short version

- Everything Grant Desk keeps stays inside Atlassian, on your own Jira site. Grant Desk has no server of its own and sends nothing anywhere else.
- Grant Desk follows Jira's permissions. If you cannot open an application's work item in Jira, Grant Desk shows you nothing about it.
- No passwords, no payment details, no files.

## What Grant Desk keeps

**In Jira, as ordinary work items and comments.** When you set up an application, Grant Desk creates a work item for it and a task for each step and document, with due dates. It adds comments for draft reviews, "Should we apply?" checks, stage changes, edits and deadline reminders. These belong to your team, like anything else in Jira.

**In Grant Desk's own storage on your site.** For each application:

- what was taken from the funder's call: title, funder, deadline, amount, a short summary, a link to the call, eligibility conditions, scoring criteria, required documents and reporting duties;
- the stage (drafting, submitted, awarded and so on), the day it was marked submitted, the date the funder expects to decide (if given), and the award amount and dates if it is won;
- the ten most recent draft reviews (a score, strengths and gaps), and the latest "Should we apply?" check;
- the reporting schedule, and a note of which reminders and decision follow-ups were already posted;
- the Atlassian account ID of the person who set it up (a code, not a name or email).

For each Jira project, an optional **organisation profile**: what your organisation is (type, country, year registered, sectors and similar facts) so the assistant can check eligibility. It holds no names of people.

**Task owners** are not kept by Grant Desk: a task's owner is its assignee in Jira, set from the Grants page as you, and shown with the name and picture Jira gives. Grant Desk never reads or keeps anyone's email address.

**What Grant Desk does not keep:** the drafts you paste for review (only the score and notes about them), passwords, payment details, uploaded files, or anything about you beyond that account ID.

## Where it is kept

In Atlassian's own cloud, as part of your Jira site. Grant Desk is a Forge app, which means it runs on Atlassian's platform. Atlassian says that an app's stored data is kept in the same place as the Jira site it serves. Nothing is copied to another company or server.

The assistant in Rovo (Atlassian's AI chat) reads the call or draft you paste, and its answers stay inside Atlassian. Grant Desk does not use any outside AI service.

Grant Desk also offers four read-only tools (list applications, read one, read the organisation profile, preview a reporting schedule) to AI agents through Atlassian's own MCP service. Your organisation's own Rovo Studio agents can use them. An outside AI client can use them only if a site or organisation admin switches that on and the person connecting approves it on Atlassian's consent screen; that connection is your organisation's own choice. Every such call runs as that person, so they see only what Jira already lets them see. Grant Desk itself sends nothing anywhere.

## Who can see it

- Grant Desk asks Jira, as you, before it shows or changes anything. You see an application only if Jira lets you open its work item. You can change it (stage, edits, removal, task dates, reporting schedule) only if Jira lets you edit work items in that project. Giving a task an owner is asked of Jira as you too, so Jira decides who may assign and who may be assigned.
- The organisation profile can be read by anyone who can see the project, and changed by anyone who can create work items there.
- Comments Grant Desk adds are visible to whoever can see the work item, as usual in Jira.
- The daily deadline check runs as the app, because no person is signed in at that moment. It only reads the tasks of applications set up in Grant Desk, and only adds comments to that application's own work item and to its overdue tasks in the same project. In those comments it mentions each task's owner (its assignee in Jira), so Jira notifies them by email and in Jira; the mention comes from "Grant Desk", not from a person. It never mentions anyone who is not the task's assignee. Jira also tells the work items' watchers, as it does for any comment.

## How long it is kept, and how to remove it

- **One application:** "Remove from Grant Desk" on the Grants page deletes Grant Desk's record of it. The work items and comments in Jira stay; delete them in Jira if you want them gone.
- **Everything:** uninstalling Grant Desk removes its stored data. Atlassian keeps an uninstalled app's data for 28 days, so a site that reinstalls within 21 days can ask Atlassian to restore it; after that it is deleted. Work items and comments in Jira stay, because they belong to your team.

## Questions

Grant Desk was built by an independent developer for Atlassian's Codegeist 2026 hackathon. It makes no claim of certification or legal compliance. If you have a question about your data, write to the contact address on the app's Marketplace listing.

<!-- For the developer: facts about Forge storage checked on developer.atlassian.com on 27 Nov 2026 (storage-reference and hosted-storage-data-lifecycle pages). The two pages do not agree perfectly on retention after uninstall (28 days on one, "the SOC 2 retention period" on the other); this page uses the stated 28 days. Re-check before the Marketplace listing. -->
