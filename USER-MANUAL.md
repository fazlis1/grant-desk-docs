# Grant Desk user manual

Grant Desk turns a funder's call for proposals into a tracked application in Jira: one work item for the application, a task for every required document, due dates worked back from the deadline, and one page where the whole team sees every application. After an award it builds the reporting schedule as dated tasks.

Button and message names below are written exactly as Grant Desk shows them.

## 1. Quick start for judges (about ten minutes)

1. Install Grant Desk on your Jira site from this link: **[the Grant Desk installation link](https://developer.atlassian.com/console/install/74e078aa-ec22-402e-9c65-c8656600aec2?signature=AYABeDebw%2BvKOvjLFQ9FwPFufRQAAAADAAdhd3Mta21zAEthcm46YXdzOmttczp1cy13ZXN0LTI6NzA5NTg3ODM1MjQzOmtleS83MDVlZDY3MC1mNTdjLTQxYjUtOWY5Yi1lM2YyZGNjMTQ2ZTcAuAECAQB4CxqLTo9l4lqXuFjNim1xJM%2Bp%2F3TVP9xHS2BrU5DRRucBBdxBwNwCFa1CGt4lGmFhlAAAAH4wfAYJKoZIhvcNAQcGoG8wbQIBADBoBgkqhkiG9w0BBwEwHgYJYIZIAWUDBAEuMBEEDPffypz%2FbVxwRKdTXwIBEIA7lbnUWqstbH%2FabMxxusWgGLbw6%2BsqbDWXAj3bN%2F6pV%2BaBEErLAg%2F80LUIoiANKgKZDLJXiH7F82inmhYAB2F3cy1rbXMAS2Fybjphd3M6a21zOmV1LXdlc3QtMTo3MDk1ODc4MzUyNDM6a2V5LzQ2MzBjZTZiLTAwYzMtNGRlMi04NzdiLTYyN2UyMDYwZTVjYwC4AQICAHi9bVMAkme4qVQX1fQHo6ePw3H40A7cGfz7yrmSfBWMXgH8BxKeAaYdBH2vGGaQJRZjAAAAfjB8BgkqhkiG9w0BBwagbzBtAgEAMGgGCSqGSIb3DQEHATAeBglghkgBZQMEAS4wEQQMD0fAxLXOsduh4rNFAgEQgDvzuPBbVmccwLi08xxikxGBum1IrpPoFSyzICLNEWhBTPmAZMbla0jAJsW2VN3WJt7ArbiUfUs%2BJC2lcQAHYXdzLWttcwBLYXJuOmF3czprbXM6dXMtZWFzdC0xOjcwOTU4NzgzNTI0MzprZXkvNmMxMjBiYTAtNGNkNS00OTg1LWI4MmUtNDBhMDQ5NTJjYzU3ALgBAgIAeDYASx0XCjkny4iLV6vz%2BKtEGSGT6kdt0QRpkn6D%2FlVEAY3j9B13Jm0JE3AB%2BxMuPwIAAAB%2BMHwGCSqGSIb3DQEHBqBvMG0CAQAwaAYJKoZIhvcNAQcBMB4GCWCGSAFlAwQBLjARBAzWNA6WpBoF%2Fag2KG8CARCAO3%2BWYknYgrT3SKlII3PizdQU9SVOlwoATAuSNkTNcXf457YVH%2BTVi3bBVmaOw9dFap4OoTaGoFwjeY5fAgAAAAAMAAAQAAAAAAAAAAAAAAAAAGPwhJsXMRRa2yV538Bc1m%2F%2F%2F%2F%2F%2FAAAAAQAAAAAAAAAAAAAAAQAAADLHWAGgOxi%2F2xCYvSD%2BKi9TWQjZbpz3dr0ZR%2BoxLwm0PSGa1rwmC0YJqqEJf8ZsbBvLfwGFxV3pjQTjzDCYVh6Y%2BHQ%3D&product=jira)**. You must be an admin of that Jira site to install it.
2. Open any Jira project you can create work items in (newer Jira calls projects "spaces"). A software project works best; a business project works too.
3. In the row of tabs along the top of the project (Summary, Board, List...), open **More** and choose **Grants**. From then on **Grants** sits in the tab row. In an empty project you see "Welcome to Grant Desk".
4. Press **Try a sample application**. In under a minute Grant Desk makes an invented application, "Seed Grants, Round 5 (sample)", the same way it makes a real one: a work item with nine tasks dated back from the deadline (the budget and the letter of support each get an early "Request:" task), the closing time shown in your own time with a countdown, pages per criterion for the two-page pitch, a "Should we apply?" result (Check first) and a draft review scored per criterion, both marked as samples. Its details open below the table. The bar at the top shows where it is: Decide, Prepare, Review, Submit, Report. No typing needed.
5. Press **Organisation profile**. If your project had none, the sample saved one: replace it with your own facts (or any invented ones) and press **Save profile**.
6. Press **Ask Rovo** at the top right of Jira. In the chat panel, click the agent's name at the top (it says **Rovo**), type "Grant Desk" in the search box and pick **Grant Desk**.
7. Type "Set up this call in project ABC." (your project's key), paste the invented call below after it and press Return. Grant Desk shows what it read and asks you to confirm. Answer "Yes", then press **Confirm selected** on the card Rovo shows. It answers with the new key and the three nearest due dates.

   > Call for proposals: Lanternworks Innovation Fund, Seed Grants, Round 5.
   > Eligible: registered organisations of any kind, with a named project lead.
   > Funding: up to USD 15,000 for a pilot of 6 months.
   > Deadline: 31 March 2027, 17:00 London time.
   > Required documents: pitch (max 2 pages), simple budget, short video of the prototype, letter of support from a partner.
   > Scored on: impact 40%, feasibility 30%, team 30%.
   > Reports: one final report within 30 days of the end of the pilot.

8. Back on the Grants page, press **Refresh**. The new application is in the table. Press **Details** on its row: the checklist has a task for each required document, each with a due date. Point at a date (the ⓘ) to read why it falls there.
9. In the chat, ask "Should we apply for the Lanternworks application?". Answer "Yes" to record the verdicts and press **Confirm selected**. Press **Refresh** on the page: the **Should we apply?** column shows Go, Check first or No-go (Check first if your profile does not say whether a project lead is named).
10. No Rovo on your site? Use **New application** on the Grants page instead of steps 6 and 7 (section 3.2), and **Set verdicts** instead of step 9.
11. Done looking? Open the sample's details and press **Remove sample** (section 3.11).

## 2. What you need

- **Jira Cloud.** Grant Desk lives inside a Jira project as the **Grants** page and as a **Grant Desk** panel on work items.
- **Rovo** for the assistant (the chat). Everything except draft review also works on the Grants page without Rovo.
- **Project types.** Software projects: the application is an Epic and its tasks sit under it. Projects without an Epic type (business projects, for example): the application is a Task and its tasks are linked to it by a label, `grant-<key>`. Both work the same on the Grants page.
- **Permissions.** Grant Desk acts as you, so Jira's own permissions decide: you see only what you may browse, and you create only where you may create work items.

## 3. Each job, step by step

### 3.1 Save the organisation profile

The facts funders ask about your organisation, saved once per project. The assistant uses them for "Should we apply?".

1. On the Grants page, press **Organisation profile**.
2. Fill in what you know: organisation name, legal status, country of registration, year registered, years of audited accounts, countries of work, sectors, typical grant size, internal sign-off (working days before the funder's deadline), other facts funders ask about. Every field is optional. Put one item per line where the box says so.

**Internal sign-off.** If your office must approve every application before it goes out, write how many working days (Monday to Friday) it needs, for example 5. New plans then put **Internal review and sign-off** on that day and the documents four days before it. Leave it empty for no internal deadline.
3. Press **Save profile**. To leave without saving, press **Back to the Grants page**.

Anyone who may browse the project can read the profile; anyone who may create work items there can save it. Write facts about the organisation only, never about people.

### 3.2 Register a call

**With the assistant:**

1. Press **Ask Rovo** and choose the Grant Desk agent (quick start, step 6).
2. Paste the full text of the call. The assistant cannot open links, files or Confluence pages.
3. Check the summary it shows: title, funder, deadline, amount, eligibility, criteria, documents, reports, and the date the funder expects to decide when the call states one. Anything the call does not say appears as "Not stated in the call".
4. Tell it which project to use, confirm, then press **Confirm selected** on Rovo's card.
5. It answers with the new key, the number of tasks and the three nearest due dates.

**On the Grants page:**

1. Press **New application**.
2. Fill in **Title of the call** and **Funder** (both required), and whatever else the call states: **Deadline** (`YYYY-MM-DD`), **Closing time** (the time and the funder's time zone as Area/City, for example `17:00 Europe/Brussels`), **Decision expected** (when the funder says it will decide, `YYYY-MM-DD`; it must be after the deadline), **Funding amount**, **Summary**, **Link to the call**, **Eligibility**, **Evaluation criteria** (one per line as `Name | weight`), **Required documents** (keep a page limit in the name, for example `Project narrative (max 10 pages)`), **Reporting after award**.
3. Press **Create application**. The page says "Created KEY with N task(s)." and opens it.

If the same title and funder already exist in the project, you see "This call is already on the Grants page as KEY". Press **Create a second application** only if you really mean to apply twice (a new round, for example); otherwise **Cancel**. The assistant never makes the second copy.

### 3.3 Should we apply?

Grant Desk compares each eligibility condition with your profile and gives each one a verdict: met, not met or unclear. Code, not the assistant, works out the outcome: **No-go** if any condition is not met, **Check first** if any is unclear, otherwise **Go**.

**With the assistant:** ask "Should we apply?" and name the application. Check the verdicts, confirm, then press **Confirm selected**. Where the profile is silent, the verdict is "unclear" with "the profile does not say".

**By hand:** open the application (**Details**), find **Should we apply?**, press **Set verdicts** (or **Change verdicts**), choose Met, Not met or Unclear for each condition, add a reason if you like, and press **Save**.

Each result is also posted as a comment on the work item. Grant Desk never changes the stage for you; after a No-go it suggests Closed and leaves the choice to you. It is advice from your own profile, not a legal opinion.

### 3.4 Read the pipeline

The Grants page shows five tiles and a table with each application's funder, stage, health, next date, checklist progress, draft readiness and "Should we apply?" outcome.

- **Tiles:** Open applications, Due within 14 days, Overdue tasks, **Not yet decided** (the funding amounts of applications being prepared or with the funder) and **Awarded in** this year (award amounts, by the year of the award date). Amounts are added up per currency and never converted; an amount written "up to" stays "up to"; an amount Grant Desk cannot read is counted, not guessed.
- **Health** (On track, At risk or Blocked): worked out by Grant Desk's code, never by the assistant, from days left, overdue tasks, how many documents are done, the latest draft readiness, the "Should we apply?" outcome and tasks due soon with no owner; after an award, from the reports. Point at it to read the reasons. **Blocked** means the deadline passed, the outcome is No-go, three or more tasks are overdue, or the deadline is a week away with under half the documents done (after an award: a report is overdue). **At risk** means something needs a look: an overdue task, "Check first", the deadline within two weeks with documents still open, no review yet or a readiness under 60, a task due soon with no owner; after an award, a report due within two weeks or no reports planned. Submitted applications show "With the funder"; closed and declined ones show none.
- **Needs you first:** above the table, up to three applications that are Blocked or At risk, worst first, each with its reasons and an **Open** button. When nothing is, it says "Everything is on track".

- **Show:** filters the table. The page opens on **Active** (everything except closed and declined); the others are All, Open, Submitted, Awarded, Closed or declined. If the application open below the table is hidden by the new filter, it closes.
- **Next date** is the one date each application is waiting on: the submission deadline before an award, the next report not yet done after one. A submitted application says "Waiting for the decision". Rows with the soonest date (or the most overdue) come first, then rows with no date; closed and declined rows come last and never show overdue warnings.
- The table shows ten applications at a time; page numbers under it move between pages.
- Days left: red at 7 days or fewer (or past), amber from 8 to 21, green beyond. Shown for Prospect and Drafting only.
- **Details** opens the application below the table. At the top, the journey bar: Decide, Prepare, Review, Submit, Report, with the current step highlighted and one line saying what comes next. Decide is done once "Should we apply?" says Go or Check first, or the application is past Prospect; Prepare when the eligibility and document tasks are done; Review when the internal review task is done; an awarded application is at Report. Below it: summary, checklist with due dates, evaluation criteria, "Should we apply?", the latest draft review, and reports.
- **Refresh** reads everything again from Jira. If Jira is busy, Grant Desk waits a moment and tries again by itself; if it still cannot, it says so and asks you to try again in a minute.
- You can also ask the assistant "Which grant deadlines are coming up?".
- **Coming up in the next 60 days** (below the table): a bar chart of dated items by week (deadlines, documents and tasks, reports; each week named by its Monday) and the next five items with their dates. Overdue items are not drawn; a line under the chart counts them.
- **Monday brief** (at the bottom): press **Show the brief** for a plain-text summary of the week, ready to copy into an email to your director: what needs attention and why, what is overdue, due this week and next week, reports later in the month, and what is waiting on a funder. Every count and date in it was worked out by Grant Desk.
- **Moments** in the detail view: when an application is awarded, "Funded. Congratulations to the team." with a **Set up reports** button that opens the reporting form right there (section 3.8), and **Ask the assistant**, which opens Rovo chat with the Grant Desk agent and the request typed in (both while no report is planned); when it is declined, a kind message asking what the funder said, to note on the work item; when every document task is done before the deadline, "All documents ready, N days before the deadline".
- Under the journey bar, the application's health with its reasons, the same as in the table.

### 3.5 The panel on a work item

Open the application's work item (or any of its tasks) in Jira and open the **Grant Desk** panel. On the application it shows the stage, days left, the health signal with its reasons (as on the Grants page), deadline, the closing time in your own time with a countdown (when the call gave one), checklist progress, latest readiness score and "Should we apply?" outcome. On a task it names the application it belongs to and why the task's date falls where it does. On any other work item it says "Not a Grant Desk item."

### 3.6 Review a draft (assistant only)

1. In the chat, say which application and paste the draft's text.
2. The assistant reads the funder's recorded criteria, scores each from 0 to 10 and gives a readiness score from 0 to 100, with strengths and gaps. It is told to be an honest reviewer, not a cheerleader.
3. It saves the review after Rovo's **Confirm selected** card. The application's **Latest draft review** shows the score, the score per criterion with the weakest first (marked **Weakest** only when one score is lower than all the others) beside a bar chart with the weakest bar on top, the gaps, and recent scores; from the third review on, a line chart shows readiness over the reviews. The review is also a comment on the work item.
4. **Reviewer 2.** Ask for "the Reviewer 2 version" (or a tough review) and the assistant reads your draft as the famously demanding second reviewer: three sharp lines pointing at exact sentences, the questions the panel will ask, and what would change its mind. The scores stay honest; Reviewer 2 notices more, it does not mark lower. The gaps it saves start with "Reviewer 2:".

### 3.7 Record an award

- **On the page:** open the application and choose **Awarded** in the stage menu beside the funding amount.

**Submitted early.** When you choose **Submitted**, Grant Desk keeps the day (in your own time) and shows "Submitted 3 days early" beside the funder's name, and says so in the stage comment. On the deadline day it says "Submitted on the deadline day"; after it, how many days late. Choosing Submitted again later (after sending it back to Drafting) counts the new day.
- **With the assistant:** say "We won the grant" and name the application. Give the amount if you want it recorded; the assistant never assumes it is the amount in the call.

**Not funded? Keep what the funder said.** Choose **Declined** in the stage menu. The message "Sorry. This one was not funded." has a box, **What did the funder say?** Write their feedback there and press **Save the feedback**. Grant Desk keeps it on the application and adds it as a comment. With the assistant, say "GRANT-12 was declined, they said the impact was not convincing": it passes your words as the note, never its own.

**Your history with this funder.** Open any application and, if your project has applied to the same funder before, the box **Your history with this funder** says so: "You have applied to this funder twice before: declined 2025 (feedback: impact not convincing), awarded 2026 (USD 60,000)", with each earlier application, its year and its last review score. Names are matched ignoring capitals, punctuation and words such as "the", "foundation", "fund" and "trust", so "The Marlowe Foundation" and "Marlowe Fund" count as one funder. It only looks inside the same Jira project, and leaves out applications you may not see. The assistant mentions this history when it sets up a new call and when it answers "Should we apply?".

### 3.8 Build the reporting schedule (on the page or with the assistant)

**On the Grants page.** Open an awarded application. Press **Set up reports** (in the "Funded" message while no report is planned, or **Add reports** next to "Reports due to the funder" once some are).

1. Check **Award starts** and **Award ends**. They are filled in from the record when Grant Desk already knows them. Repeating reports and those counted from the start need the start; those counted from the end need the end.
2. Each row is one report. Names are filled in from the call's reporting obligations; type over them if you like. For each, choose when it is due under **Due**: **On a fixed date** (pick the date), **Every N months** (type the months), **Every N months + G days** (months, and the days of grace after each period), **N days after the start**, **N days after the end** (type the days), or **On the end date**. A row left on **Leave out** is skipped. **Add another report** gives up to six rows.
3. Press **Preview dates**. Grant Desk lists every report task it would create, with its date and rule, worked out by the same code the assistant uses. Reports already scheduled are named and skipped. If something is missing, it says what, in plain words, and creates nothing.
4. Press **Create N tasks**. Each report becomes a task with its due date, listed under **Reports due to the funder**, and a green message says how many were made (and names any Jira refused). Change anything in the form and the preview goes away, so what is created is always what you saw.

Example: award 1 March 2027 to 31 August 2028, "Audit certificate", **N days after the end**, 90: due 29 November 2028.

**With the assistant.**

1. Say "We won the grant - set up the reporting schedule", or ask after recording the award.
2. Give the award's start and end dates when asked.
3. The assistant picks a rule for each report (for example "every 3 months + 30 days" or "60 days after end") and shows a preview. Code calculates every date; the assistant never does.
4. Confirm, then press **Confirm selected**. Each report becomes a task with its due date, listed under **Reports due to the funder**.

Asking twice is safe: reports already scheduled are skipped and named as such.

**The award was extended.** Open the application, press **Edit** and change **Award ends** (it shows once the application is awarded). Press **Save changes**. "The award end moved. Re-plan the reports?" lists what changes: reports counted from the end ("60 days after end", "at end") move with it, and a longer award adds the periods it now covers, for example "Progress report (3 of 3)". Fixed dates and reports counted from the start stay. Press **Apply new dates** to move and add them, or **Keep current dates**. Reports already done never move. If the award got shorter, reports now after its end are listed, never deleted: close them in Jira if the funder agrees.

**Closing a grant.** When the last report (the one with the latest date) is marked done in Jira, the application shows "The final report is done. Close this grant?" with three checks: the final financial report has gone to the funder, records are filed and kept as long as the funder's terms require, and lessons are noted. It names any earlier report still open. Tick all three, write the lessons if you like, and press **Close this grant**. The stage becomes Closed with a thank-you line, and the lessons show in this funder's history next time.

### 3.9 Change a deadline

1. Open the application and press **Edit**. You can change **Title of the call**, **Funder**, **Deadline**, **Closing time**, **Funding amount** and **Decision expected**. Changing only the closing time moves no task. The decision date must stay after the deadline: if you move the deadline past it, change both together.
2. Press **Save changes**. If the deadline moved, "The deadline moved. Move the task dates too?" lists each unfinished task with its current and new date.
3. Press **Apply new dates**, or **Keep current dates**. Nothing moves until you choose. Finished tasks and report tasks are never moved.

### 3.9a Give each task an owner

The checklist has an **Owner** column with each task's assignee in Jira and their picture ("No owner" when nobody is assigned). Under the checklist, **Give a task an owner**:

1. Choose the task in **Task**.
2. Type a name in **Owner** and pick the person.
3. Press **Set owner**. Jira assigns the task and tells that person, as it does for any assignment. **No owner** takes the owner away.

Grant Desk asks Jira as you, so Jira decides who may assign tasks and who may be assigned. Grant Desk stores nothing about people: the owner lives in Jira's own assignee field.

### 3.10 Check deadlines now

Press **Check deadlines now** at the top of the Grants page. It runs the daily deadline check for this project at once and tells you what it posted, for example "Checked 4 applications: no reminder was due." See section 5.

### 3.11 Remove an application

**The sample:** open it and press **Remove sample**. It moves to closed (a comment says so on its work item) and leaves Grant Desk at once. Its work items stay in Jira; delete them there if you like. **Try a sample application** then makes a fresh one. There is one sample per project: pressing the button again while it exists opens it.

**Any other application:**

1. Open the application and press **Remove from Grant Desk**.
2. Read the warning and press **Remove**, or **Keep it**.

Grant Desk forgets its own record (reviews, award details, report schedule). The work items in Jira stay exactly as they are, with their comments. If an application's work item was deleted or moved, its row says "Not found in Jira" or "Moved to KEY" and the button is highlighted.

### 3.12 What needs doing this week (assistant)

Ask the assistant "What needs doing this week?" (one of its suggested questions) and name the project. Grant Desk's code works out the agenda: what is overdue, due this week, due next week, reports coming in the next 30 days, and what is waiting on the funder. Closed and declined applications are left out, and an awarded grant is judged only by its reports. The assistant presents that agenda and adds a short version ready to paste into an email to your director. It changes nothing. The same brief, built entirely in code, is on the Grants page under **Monday brief** (section 3.4).

After each answer the assistant suggests one or two next questions as buttons (for example "Should we apply?" after setting up a call, or the Reviewer 2 version after a draft review). Pressing one only asks it; nothing is created without your confirmation.

## 4. How dates are planned

Grant Desk works every date out in code from the deadline, never by guessing, and every task says why its date falls where it does (in the task's description in Jira, on the ⓘ beside the date on the Grants page, and in the panel on the task):

- **Confirm eligibility:** two days from today, or earlier if anything else is due sooner.
- **Request: a slow document:** letters of support, partner documents, a signature from the head of the institution, ethics approval, portal registration, audited accounts, a bank letter, the budget (finance sign-off) and CVs need someone else to act, so each gets an early request task. It falls before the document's own date by the usual time it takes: 21 days for a letter of support, 28 for partner documents, 14 for a head-of-institution signature, 42 for ethics approval, 21 for portal registration, 14 for audited accounts (to find the signed copies), 7 for a bank letter, 14 for the budget, 10 for CVs. Grant Desk recognises them by their names.
- **Prepare: each required document:** seven days before the deadline.
- **Internal review and sign-off:** three days before, or your office's internal sign-off day from the organisation profile when that is earlier (the documents then fall four days before it).
- **Submit application:** one day before.

**No weekends.** A date that falls on a Saturday or Sunday moves to the Friday before. If that Friday is today or already past, it moves to the Monday after instead, unless that Monday is the deadline day itself. Public holidays are not known to Grant Desk: check dates near them yourself.

When the deadline is close, the dates are squeezed so nothing lands before tomorrow or after the deadline, and Grant Desk warns you that the buffers were shortened. A slow document whose request is already late is named in the message ("Ask for these at once"). With no deadline, the tasks are created without dates.

**Example.** Today is Friday 27 November and the deadline is Wednesday 13 January. Documents: Wednesday 6 January. A letter of support is requested 21 days before that: Wednesday 16 December. Review: 10 January is a Sunday, so Friday 8 January. Submit: Tuesday 12 January. Eligibility: 29 November is a Sunday and the Friday before is today, so Monday 30 November.

**The closing time in your time.** When the call states a closing time, Grant Desk keeps it with the funder's time zone and shows it in yours with a countdown, for example "Closes 17:00 Brussels = 21:00 Karachi, Wed 16 Dec" and "19 days 4 hours left", on the application's details and in its panel. Due dates stay dates in the funder's zone.

**Writing to the weights.** When a required document's name carries its page limit ("Project narrative (max 10 pages)") and the criteria have weights, the details show pages per criterion, in half pages that add up to the limit: "Impact (40% of the score): about 4 pages".

## 5. The deadline watch

Once a day Grant Desk checks every application by itself:

- **Prospect or Drafting with open tasks:** one comment on the application when the deadline is 14, 7, 3 and 1 days away.
- **Awarded:** one comment for each report task that has just become overdue.
- **Submitted, with a decision date that has passed:** one gentle comment, "The funder expected to decide by 15 Mar 2027. Any news?". Set the stage to Awarded or Declined when you hear; if the funder moved the date, change it with **Edit** and Grant Desk asks again once after the new date. The details show "Date passed. Any news?" meanwhile.

**Reminders reach people.** In a deadline reminder each open task is listed with its owner mentioned (or "no owner yet"), so Jira emails and notifies them. Each task that is already overdue also gets a short comment of its own, mentioning its owner. Grant Desk only ever mentions a task's own assignee, by their Atlassian account, and never anyone else.

Each reminder is posted once. The comments come from **Grant Desk** (the app), not from a person, and Jira notifies the work item's watchers as it does for any comment. The daily check counts days in UTC; **Check deadlines now** does the same check straight away.

## 6. For site admins: Grant Desk's tools in your own agents

Grant Desk offers four read-only tools to other AI agents through Atlassian's MCP service: list applications, read one application, read the organisation profile, and preview a reporting schedule. Nothing that creates or changes anything is offered; those stay with the Grant Desk agent, which always asks first.

- **In Rovo Studio:** when you build your own agent, Grant Desk's tools can be added to it.
- **In an outside AI client that speaks MCP:** this is off until a site or organisation admin switches it on in Atlassian Administration (Apps, Sites, your site, Connected apps, Grant Desk). The person connecting then approves it on Atlassian's own consent screen.

Every call made through these tools runs as the person using them, so Jira's permissions decide what they can see, exactly as on the Grants page.

## 7. Questions and answers

**My project has no Epic type.** Grant Desk makes the application a Task and links its tasks to it with a label. Everything else works the same.

**A task has no due date.** Some projects do not show the due date field. Grant Desk then creates the task without a date and says so in its message.

**What does "Not stated in the call" mean?** The call did not say. Grant Desk never fills a gap with a guess; add the fact yourself with **Edit** if you learn it.

**Which "today" does Grant Desk use?** The date in your Atlassian profile's time zone, shown under the tiles ("Dates are counted from today in ..."). If Jira cannot tell it, UTC. The daily deadline watch always uses UTC.

**Who can see an application?** Anyone Jira lets see its work item. Grant Desk asks Jira before every operation.

**Does Grant Desk cost anything or send data elsewhere?** No. It runs on Atlassian's own platform and stores its records there. See `PRIVACY.md`.
