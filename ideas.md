# Cookie feature ideas

Cookie's biggest opportunity is to connect email, tasks, calendar, documents and automations into a personal productivity assistant. These proposals build on features Cookie already has. The [suggested roadmap](#suggested-roadmap) ranks ten ideas to explore first.

## 🍪 Features that could make Cookie stand out

### 1. Spaces — Permanent project workspaces

Give users the option to turn a temporary Bucket into a persistent workspace.

For example, a **Japan Holiday** space could contain:

- Flight confirmation emails
- Hotel bookings
- Calendar events
- Packing checklist
- Itinerary document
- Tickets and attachments

Cookie could suggest related items automatically. Users could also ask questions scoped to a single space.

### 2. Paper Trail 2.0

Turn Paper Trail into a personal purchase and transaction manager.

- 📦 Package tracking and expected deliveries
- 💰 Monthly spending summaries
- 🔄 Recurring payments and subscription costs
- 📅 Return windows and warranty expirations
- 📈 Price increase detection
- 💳 Outstanding refund tracking

Imagine opening Cookie and seeing _“Your headphones have three days left in their return window.”_

### 3. Catch Me Up

Create a personalised briefing for when you've been away. Choose **Since yesterday**, **Since Friday**, **While I was away** or a custom date range.

Cookie would summarise:

- Decisions made in email conversations
- Things requiring your attention
- Changed or cancelled meetings
- New deadlines
- Tasks completed and outstanding
- Conversations that have already resolved themselves

This could be particularly useful after a holiday or a busy week.

### 4. Cookie Timeline

Show a unified, chronological history of activity across Cookie.

```text
Today
  09:00   Received proposal from James
  09:15   Created task — Review proposal
  10:30   Edited Project Requirements
  11:00   Attended project meeting
  11:45   Sent revised proposal
  12:00   Completed review task
```

Filter by person, project, date or activity type. The timeline could also help answer questions like _“What did I work on last Tuesday?”_

## 📧 Email improvements

| Feature                   | What it would do                                                                                                       |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| **Attachment Comparison** | Compare two versions of an attached document and highlight changes. [Proposal](#attachment-comparison-proposal) below. |
| **Smart Snooze**          | Snooze until a particular person replies, a meeting ends or a related task is completed.                               |
| **Reply Coverage**        | Highlight questions in the original email that your draft hasn't answered.                                             |
| **Rule Simulator**        | Preview which existing emails a new rule would affect before enabling it.                                              |
| **Sender Cleanup**        | Show senders you routinely ignore and offer bulk archive, unsubscribe or notification controls.                        |

### Attachment Comparison proposal

Not started. This design was drafted in December 2026 and set aside before any code was written.

**What it is for:** seeing what a correspondent changed between two drafts of a document without opening both files side by side.

**How it would work:**

- **Starting it:** a **Compare** button on an attachment in an open email. It offers earlier attachments from the same conversation, with a file of the same or a similar name preselected as the older version, and lets you pick any other attachment of the same kind.
- **What you see:** a full-width panel showing the document's text once, with added text highlighted green and removed text struck through in red. It has a count of changes, next and previous change buttons, and a switch to show only the changed paragraphs.
- **File types:** PDF, Word (`.docx`) and plain text or Markdown. Spreadsheets, images, scanned PDFs with no text layer and old `.doc` files say plainly that they cannot be compared.
- **Scope:** wording only. Layout, fonts, images and tracked changes inside a Word file are ignored.
- **Limits:** files over 20 MB are refused, and everything stays on the device.

**What building it involves:**

- Cookie-Web has no PDF or Word reader and no comparison code today, so it needs a library for each. Pulling text out of PDF and Word files is most of the work; plain text alone would be a much smaller job.
- The web app already fetches an attachment's bytes through the signed-in API (`GET /messages/attachment-content`), so the comparison can run entirely in the browser. No Worker or database change is needed.
- The readers are large, so they should load on demand to stay inside the bundle budgets.

**Open question:** which documents matter most. If it is mainly contracts and proposals sent as Word or PDF, the design above stands. If plain text is enough, it shrinks considerably.

## ✨ AI and personalisation

### 5. Cookie Memory

Allow Cookie to remember useful information about you across conversations. For example:

- My working hours are 9 am to 5 pm.
- I prefer short, informal emails.
- Fridays are reserved for focused work.
- James is my accountant.
- My preferred departure airport is Manchester.

Provide a dedicated page where you can inspect, edit or remove every remembered fact.

### 6. AI Today — Evening Edition

Complement the existing morning dashboard with an end-of-day review.

> **Your day in review**
>
> You completed 8 tasks, cleared 34 emails and attended 3 meetings.
>
> Two commitments remain outstanding. Tomorrow has 4 meetings and approximately 2½ hours of free time.
>
> Your electricity bill is due on Thursday.

Include a **Plan Tomorrow** button to review suggested task scheduling.

### 7. Proactive Suggestions

Cookie could notice useful patterns without requiring a manually configured automation.

- “You've archived the last 12 emails from this sender. Create a rule?”
- “You regularly schedule this meeting on Mondays. Make it recurring?”
- “You usually reply to Sarah within an hour. This message is still unanswered.”
- “You've received three invoices from this supplier. Track future payments?”

Every suggestion should be dismissible, with a **Don't suggest this again** option.

### 8. Natural-language command bar

Expand the existing command palette to support actions described in plain English.

- `Move tomorrow's unfinished tasks to Friday`
- `Find all invoices over £100 from last month`
- `Create a document summarising this conversation`
- `Block out two hours next week to work on Cookie`
- `Show me everything related to my car insurance`

Show a preview before performing changes.

## 📅 Calendar and Tasks

- **Focus Mode** — Pick a task, start a timer, silence non-essential notifications and display only related material.
- **Daily Capacity** — Compare estimated task durations against available calendar time and warn when you're overcommitted.
- **Task Dependencies** — Mark tasks as blocked until another task is completed.
- **Task Templates** — Create reusable groups of tasks and subtasks for recurring processes.
- **Travel Time** — Add preparation and travel buffers around appointments.
- **Meeting Follow-through** — Turn meeting notes into suggested tasks, decisions and follow-up emails.
- **Someday Review** — Periodically resurface tasks that have been sitting untouched.
- **Habit Tracking** — Track recurring routines, streaks and completion history alongside regular tasks.

## 📄 Documents and knowledge

- **Properties** - Edit the documents properties inside a nice looking UI at the top, which also supports background colors, changing icons for notes and tags.
- **Backlinks** — Link documents, emails, tasks and events using `[[...]]` references.
- **Web Clipper** — Save articles, selected text and webpages directly into Cookie Documents.
- **Document Version History** — Browse changes, compare revisions and restore previous versions.
- **Voice Notes** — Record, transcribe and extract actions from spoken notes.
- **Personal Wiki** — Automatically suggest connections between related documents.
- **Read Later** — Save individual articles and newsletters from The Feed into a persistent reading list.
- **Daily Journal** — Enrich daily notes with completed tasks, meetings, significant emails and personal reflections.

## ⚡ Automations

| Feature                  | Example                                                          |
| ------------------------ | ---------------------------------------------------------------- |
| **Event-based triggers** | When an email arrives from a supplier, extract the invoice.      |
| **Conditional logic**    | If an invoice exceeds £500, create a high-priority task.         |
| **Automation dry runs**  | Show what an automation would do without changing anything.      |
| **Approval inbox**       | Collect proposed actions for review before execution.            |
| **Automation chaining**  | Run a second automation when the first finishes successfully.    |
| **Run comparisons**      | Highlight what changed since the previous automation run.        |
| **Automation builder**   | Build workflows visually using triggers, conditions and actions. |
| **Cost dashboard**       | Show AI usage and estimated costs per automation.                |

## 📱 Smaller quality-of-life features

- Drag an email directly onto a calendar time slot.
- Copy a permanent link to any Cookie item.
- Pin favourite searches to the sidebar.
- Use a global keyboard shortcut for quick capture on desktop.
- Add iOS Home Screen widgets for today's tasks and the next meeting.
- Offer notification actions for Done, Snooze and Reply.
- Make the sidebar order customisable.
- Show recently viewed items across all apps.
- Reopen the last closed email or document with a keyboard shortcut.
- Create notification profiles for work, personal time and holidays.
- Offer custom accent colours and additional themes.
- Provide a unified recycle bin with restore options.

## Suggested roadmap

| Priority | Feature                 | Estimated effort | Impact    |
| -------- | ----------------------- | ---------------- | --------- |
| 3        | Automation Dry Runs     | Medium           | High      |
| 5        | Daily Capacity          | Medium           | High      |
| 6        | Catch Me Up             | Medium           | High      |
| 7        | Event-based Automations | High             | Very high |
| 8        | Spaces                  | High             | Very high |
| 9        | Paper Trail 2.0         | High             | Very high |
| 10       | Cookie Memory           | High             | Very high |

These are preliminary estimates based on Cookie's existing architecture. Each feature still needs engineering review.

**Commitments** is the standout idea. Cookie already handles incoming emails, outgoing messages, tasks and follow-ups. Connecting them could help people keep track of what they've agreed to do without having to remember to create a task first.
