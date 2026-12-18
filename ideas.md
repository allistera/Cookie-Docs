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

### 5. People — Everything about one person

Open a person and see everything you have going on with them. The Contact insights drawer already keeps a company, role, LinkedIn link and private note for a sender, and lists their recent emails. A People page could add:

- Conversations, with the ones waiting on a reply first
- Files you have sent each other
- Past and upcoming events with them
- Open commitments in both directions
- Birthdays and other dates worth remembering

Cookie could also suggest a **Keep in touch** reminder for someone you used to write to often and have not heard from in months.

### 6. Trips — An itinerary built from your bookings

Paper Trail already recognises booking confirmations. Cookie could group the flights, hotels, trains and car hire for one journey into a trip.

- ✈️ Each leg in order, with local times and booking references
- 📅 Calendar entries in the right time zone
- 🎫 Tickets and boarding passes pulled from the attachments
- ⏰ A reminder when check-in opens

Imagine seeing _“Your flight to Tokyo leaves on Friday. Online check-in opens tomorrow at 10:05.”_

Trips need events that carry a time zone, which is listed under [Calendar and Tasks](#-calendar-and-tasks).

### 7. Aliases — A different address for every sign-up

Cookie receives mail sent to any address at your domain, and records which address each email was sent to. Nothing shows this yet. An Aliases page could:

- List every address that has received mail, with how much arrives and who sends it
- Create a new address in one click when you sign up somewhere
- Show when an address you gave to one company starts getting mail from another, which means it was passed on
- Switch an address off, so mail to it is held like mail from a blocked sender
- Tag or file mail by the address it was sent to

## 📧 Email improvements

| Feature                      | What it would do                                                                                                                                                                                                                        |
| ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Attachment Comparison**    | Compare two versions of an attached document and highlight changes. [Proposal](#attachment-comparison-proposal) below.                                                                                                                  |
| **Smart Snooze**             | Snooze until a particular person replies, a meeting ends or a related task is completed.                                                                                                                                                |
| **Rule Simulator**           | Preview which existing emails a new rule would affect before enabling it.                                                                                                                                                               |
| **Sender Cleanup**           | Show senders you routinely ignore and offer bulk archive, unsubscribe or notification controls.                                                                                                                                         |
| **Impersonation Guard**      | Warn in the reader when a sender's name matches someone you know but the address is new, a domain is one slip from a familiar one, or a link's text names one site and leads to another. The incoming counterpart of Smart Send Checks. |
| **Send-as Addresses**        | Send and reply from your other addresses, each with its own signature, and answer invitations sent to them. Cookie sends as one address today.                                                                                          |
| **Mail History Import**      | Bring in older mail from Gmail or an mbox file, so search, the assistant, Commitments and Paper Trail cover mail from before Cookie.                                                                                                    |
| **More Rule Actions**        | Let a rule star mail, set its category, snooze it, set an expiry, create a task or send a push. A rule can only add a tag or mark mail done today.                                                                                      |
| **Rule Backfill**            | Apply a rule to mail already in the mailbox, after a preview. Rules act only on new arrivals today.                                                                                                                                     |
| **Inbox Pause Everywhere**   | Keep the pause with the account so it also holds ntfy alerts and other browsers, and let it follow a schedule such as weekday evenings.                                                                                                 |
| **Attach from Cookie**       | Attach an uploaded file, an attachment from an earlier email or a document exported as PDF, without downloading it first.                                                                                                               |
| **Save to Documents**        | File an email attachment into a Documents folder, with a link back to its email.                                                                                                                                                        |
| **Capture by Email**         | Forward or send mail to a `tasks@` or `notes@` address at your domain to create a task or a document. Only mail from your own addresses would be accepted.                                                                              |
| **Follow Sites in The Feed** | Add RSS feeds, so blogs without a newsletter appear in The Feed beside the day's newsletters.                                                                                                                                           |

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

### 8. Cookie Memory

Allow Cookie to remember useful information about you across conversations. For example:

- My working hours are 9 am to 5 pm.
- I prefer short, informal emails.
- Fridays are reserved for focused work.
- James is my accountant.
- My preferred departure airport is Manchester.

Provide a dedicated page where you can inspect, edit or remove every remembered fact.

### 9. AI Today — Evening Edition

Complement the existing morning dashboard with an end-of-day review.

> **Your day in review**
>
> You completed 8 tasks, cleared 34 emails and attended 3 meetings.
>
> Two commitments remain outstanding. Tomorrow has 4 meetings and approximately 2½ hours of free time.
>
> Your electricity bill is due on Thursday.

Include a **Plan Tomorrow** button to review suggested task scheduling.

### 10. Proactive Suggestions

Cookie could notice useful patterns without requiring a manually configured automation.

- “You've archived the last 12 emails from this sender. Create a rule?”
- “You regularly schedule this meeting on Mondays. Make it recurring?”
- “You usually reply to Sarah within an hour. This message is still unanswered.”
- “You've received three invoices from this supplier. Track future payments?”

Every suggestion should be dismissible, with a **Don't suggest this again** option.

### 11. Natural-language command bar

Expand the existing command palette to support actions described in plain English.

- `Move tomorrow's unfinished tasks to Friday`
- `Find all invoices over £100 from last month`
- `Create a document summarising this conversation`
- `Block out two hours next week to work on Cookie`
- `Show me everything related to my car insurance`

Show a preview before performing changes.

### 12. Cookie Assistant that can act

The assistant answers questions about mail, documents and tasks. It cannot change anything, and a conversation is lost when the tab reloads. Automations already give a model Cookie's tools, so the chat could use the same ones.

- `Reply to Sarah saying Thursday works` prepares a draft for you to send
- `Add the actions from this email as tasks due Friday`
- `Move my 2pm to tomorrow`
- Ask about the email, document or task you have open, instead of handing the email to ChatGPT in a link
- Keep past conversations, on every device

Every change would show a preview first, as the command bar above would. Sending mail would stay something only you do.

This one has a deadline. The assistant is the last feature on `gpt-4o-mini`, which OpenAI removes on 14 January 2027. It runs inside Meilisearch, which the GPT-5.6 and GPT-6 models do not work with yet. Switching to another model is the stopgap. Rebuilding the chat on the automations runner removes the dependency.

### 13. Learn from Corrections

Cookie sorts every email as it arrives, and most corrections are forgotten afterwards. **Not important** is the exception: it remembers the sender. The same could apply when you:

- Remove a tag Cookie applied, or add one it missed
- Change an email's category
- Move mail out of Spam, or report spam it let through
- Press **Keep** on mail that was due to expire

Corrections would become examples for the classifier, listed on a page where each can be removed.

### 14. AI Controls in One Place

Cookie's AI features are switched on and off in different places, and two of the switches, Writing suggestions and Reply coverage, are kept in one browser only. One Settings page could list every AI feature with:

- What it does and what it sends to the AI model
- A switch that is kept with the account
- This month's use and estimated cost

## 📅 Calendar and Tasks

- **Focus Mode** — Pick a task, start a timer, silence non-essential notifications and display only related material.
- **Task Templates** — Create reusable groups of tasks and subtasks for recurring processes.
- **Travel Time** — Add preparation and travel buffers around appointments.
- **Meeting Follow-through** — Turn meeting notes into suggested tasks, decisions and follow-up emails.
- **Someday Review** — Periodically resurface tasks that have been sitting untouched.
- **Habit Tracking** — Track recurring routines, streaks and completion history alongside regular tasks.
- **Reminders** — Alert before an event starts and at a task's due time, through browser notifications and ntfy. Only new mail raises an alert today.
- **Event Guests** — Invite people to a Cookie event. Cookie would send the invitation and any changes, and show who accepted, as it already answers invitations from others.
- **Time Zones** — Give an event a time zone so it stays correct when you travel, and show a second zone beside the day and week views.
- **Richer Repeats** — Repeat an event every two weeks or on the last Friday, and change or move one occurrence without changing the rest. Tasks already repeat this way.
- **Working Hours** — Set your working days and hours once. Daily Capacity assumes 9:00 to 17:00, and Share availability asks each time.
- **Booking Page** — Share a private link where someone picks from your free times. Cookie adds the event and emails both of you. Share availability only inserts proposed times as text.
- **Invitation Conflicts** — Show what is already on your calendar at that time on an invitation card, and offer to propose another time.
- **Tasks from Email** — Add an open email to Tasks with a link back to the conversation, and offer to complete the task once you reply.
- **Commitments in Tasks and Calendar** — Show open promises on their due day in Today, Upcoming and the calendar, and turn one into a task.
- **Meeting Notes** — Start a notes document from an event, filled in with its time and details and linked both ways.
- **Learned Estimates** — Suggest an estimate for a new task from similar finished ones, so Daily Capacity stops counting unestimated tasks as 30 minutes.
- **Dependency Chains** — See a project's blocked tasks as a chain, list what can be started now, and move the tasks that wait when a blocker's date moves.
- **Two-way Todoist Sync** — Send edits and new tasks made in Cookie to Todoist. Only completions go back today, and other edits are overwritten by the next sync.

## 📄 Documents and knowledge

- **Properties** - Edit the documents properties inside a nice looking UI at the top, which also supports background colors, changing icons for notes and tags.
- **Backlinks** — Link documents, emails, tasks and events using `[[...]]` references.
- **Web Clipper** — Save articles, selected text and webpages directly into Cookie Documents.
- **Document Version History** — Browse changes, compare revisions and restore previous versions.
- **Voice Notes** — Record, transcribe and extract actions from spoken notes.
- **Personal Wiki** — Automatically suggest connections between related documents.
- **Read Later** — Save individual articles and newsletters from The Feed into a persistent reading list.
- **Daily Journal** — Enrich daily notes with completed tasks, meetings, significant emails and personal reflections.
- **Publish a Document** — Share a page through a private read-only link that can be replaced or revoked, as calendar feeds can.
- **Live Task Lists** — Insert a block that shows a project's or a saved filter's tasks inside a document, ticked in place, and turn a checklist item into a real task.
- **Import Notes** — Bring in a folder of Markdown, an Obsidian vault, or a Notion or Evernote export, keeping folders, tags and images.
- **Files in Document AI** — Let Document AI read the images and uploaded files a page refers to. It works from the page's text only today.

## 🔎 Search

- **Search Inside Files** — Index the text of PDFs and Word files, for email attachments and uploaded files alike, so search and the assistant can find what a file says. Neither is searchable today, and scanned pages would need text recognition.
- **Events in Search** — Add calendar events to unified search and the assistant, to answer questions like _“When did I last see the dentist?”_ Search covers mail, documents and tasks today.
- **Richer Mail Search** — Support `OR`, `NOT`, `is:starred`, `is:unread`, `larger:` and `filename:` in mail search and saved views. Task filters already combine terms with and, or and not.

## ⚡ Automations

| Feature                     | Example                                                                                                                                       |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| **Event-based triggers**    | When an email arrives from a supplier, extract the invoice.                                                                                   |
| **Conditional logic**       | If an invoice exceeds £500, create a high-priority task.                                                                                      |
| **Automation dry runs**     | Show what an automation would do without changing anything.                                                                                   |
| **Approval inbox**          | Collect proposed actions for review before execution.                                                                                         |
| **Automation chaining**     | Run a second automation when the first finishes successfully.                                                                                 |
| **Run comparisons**         | Highlight what changed since the previous automation run.                                                                                     |
| **Automation builder**      | Build workflows visually using triggers, conditions and actions.                                                                              |
| **Cost dashboard**          | Show AI usage and estimated costs per automation.                                                                                             |
| **Plain-English schedules** | Type “every weekday at 8am” and Cookie writes the cron expression.                                                                            |
| **Automation drafting**     | Describe an automation in Chat or the Templates prompt box, and get the name, AI Task and schedule filled in.                                 |
| **Push notifications**      | Let a run send a push through ntfy. Two templates already ask for one, and no tool sends it.                                                  |
| **Failure alerts**          | Tell you when a run fails, and retry it once. A failed run waits for its next scheduled time today.                                           |
| **Webhook triggers**        | Run an automation when a private URL is called, from a shortcut or another service.                                                           |
| **Custom MCP connections**  | Connect any MCP server by its address. Todoist is the only service in the directory.                                                          |
| **Fuller MCP server**       | Add tools for commitments, task comments, task dependencies, task labels and filters, and availability, so an agent can do what the apps can. |

## 🔒 Privacy and control

- **Agent Activity Log** — List what each connected AI client read or changed through the MCP server, with the client's name and the time, and disconnect a client from the same page. Automation runs already keep a log like this.
- **Scoped Agent Access** — Limit a connected client to chosen labels, projects, folders or calendars. A client gets read or write access to everything today.
- **Export Everything** — Download mail as mbox, tasks as CSV, documents as Markdown and calendars as ICS in one archive, on demand or on a schedule.
- **Clean Links** — Remove tracking parameters from links in mail and show where a redirect link really leads, as Cookie already removes tracking images.

## 🖥️ Desktop app

- **Default Mail App** — Open the composer when a `mailto:` link is clicked, in the desktop app and in the browser.
- **Menu Bar Item** — Show unread mail and the next event in the Mac menu bar, with quick add for a task or a note.
- **Signed App with Updates** — Sign and notarise the Mac app so it opens without the Terminal step, and let it update itself.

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
- Collapse quoted replies and signatures in a conversation.
- View an email's original source and headers, and download it as an `.eml` file.
- Print an email or a conversation, or save it as a PDF.
- Find and replace text in the open document.
- Deliver browser notifications when Cookie is closed.
- Keep sidebar, pause and other per-browser choices with the account.

## Suggested roadmap

| Priority | Feature                 | Estimated effort | Impact    |
| -------- | ----------------------- | ---------------- | --------- |
| 3        | Automation Dry Runs     | Medium           | High      |
| 6        | Catch Me Up             | Medium           | High      |
| 7        | Event-based Automations | High             | Very high |
| 8        | Spaces                  | High             | Very high |
| 9        | Paper Trail 2.0         | High             | Very high |
| 10       | Cookie Memory           | High             | Very high |

These are preliminary estimates based on Cookie's existing architecture. Each feature still needs engineering review.

**Commitments** is the standout idea. Cookie already handles incoming emails, outgoing messages, tasks and follow-ups. Connecting them could help people keep track of what they've agreed to do without having to remember to create a task first.

### Newer suggestions

The ideas added in December 2026 are not ranked against the table above. These look like the best value among them, smallest first.

| Feature                                                   | Estimated effort | Impact    | What it builds on                                                                                          |
| --------------------------------------------------------- | ---------------- | --------- | ---------------------------------------------------------------------------------------------------------- |
| Automation push notifications and plain-English schedules | Low              | High      | Two templates already ask for a push, and Cookie already turns plain English into rules, events and tasks. |
| Working Hours                                             | Low              | Medium    | Daily Capacity and Share availability, which each hold their own hours.                                    |
| Tasks from Email                                          | Low–Medium       | High      | The reader and the Tasks API. A task needs one new link to its email.                                      |
| Impersonation Guard                                       | Low–Medium       | High      | Smart Send Checks, which already compare addresses with your contacts in the browser.                      |
| Reminders                                                 | Medium           | High      | The ntfy and browser alerts that new mail already uses.                                                    |
| Aliases                                                   | Medium           | High      | The address each email was sent to, which is already stored.                                               |
| Cookie Assistant that can act                             | Medium–High      | Very high | The automations runner and its tools. The assistant's current model is removed on 14 January 2027.         |
| Event Guests                                              | Medium–High      | High      | Calendar invitations, which Cookie already reads and answers.                                              |
| Search Inside Files                                       | Medium–High      | High      | The Email attachments folder, uploaded files and the search indexes.                                       |
| People                                                    | High             | Very high | Contact insights, Commitments and the Email attachments folder.                                            |

These estimates are as preliminary as the ones above.
