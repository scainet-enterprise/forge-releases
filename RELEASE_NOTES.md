# SCAINET Forge Release Notes

> **Maintainers:** User-facing release notes mirrored to `forge-releases/RELEASE_NOTES.md` on release.
> Do **not** include internal workstream IDs (B-LC-_, F-LC-_), file paths, or technical-debt references here.

## Unreleased

## 6.87.0 (2026-12-04)

Organisation reports are now read in full. Before, an advisor seat only saw the first 8,000 characters of a long report, the Board only saw part of the company's signed Vision and Strategy, and long reports in the board pack could be cut short. Now every one of them reads the whole thing. A report that is final when it is written is also attached to the board pack, just as it already appears on the shelf.

The new spreadsheet editor is included but switched off for now. It lets you edit cells and formulas, format, fill, paste from Excel or Google Sheets, undo, and save safely, with your agent able to make changes you can review and undo. It stays off while we finish the last checks, and we will let you know when it is ready to try.

Forge is now built on a newer version of the toolkit its screens are made from. This closes the last open security alerts on Forge's building blocks. Nothing changes in how Forge looks or works.

## 6.86.0 (2026-12-04)

This is a security and maintenance update. Forge now uses newer, patched versions of several of the building blocks it is made from, including fixes for two critical security alerts and a number of smaller ones. Nothing changes in how Forge looks or works.

SCAINET's cloud connection to GitHub keeps working with the updated security library, and a new automatic test now checks that connection before every release.

## 6.85.0 (2026-12-03)

Enterprise accounts no longer see "Preview Mode" on Project Management. Forge used to check your plan once, before your account had finished loading, and then never looked again. It now waits for your plan to load and follows it from then on.

The Work tab is open again on every plan. Since 6.83.0, Free, Pro and Business accounts saw "Preview Mode" over the whole Work tab. Now Daily Flow, Jobs and Threads are on every plan, Meetings needs Pro or above (as before), and Projects stay part of Enterprise and White Label. Below Enterprise, the Projects list shows a lock and an Enterprise button instead of offering New Project, and an empty list says Projects are an Enterprise feature. Projects you already have still open read-only, and you can still archive, restore or delete them.

A plan lock no longer covers the Account menu, so you can always open it to check or change your plan.

When a model is busy and says it is under high demand, Forge now waits and tries again (after 5, then 15, then 30 seconds) instead of giving up after one quick retry. Pressing Stop cancels the wait straight away. If a provider has withdrawn a model, Forge skips it and moves on to the next one, so a briefing or job keeps going instead of failing. When a provider can't be used, the message now gives the real reason and what to do next, rather than always saying you are out of credits.

## 6.84.0 (2026-12-02)

Upgrading from an earlier version no longer loses API keys saved in the old store. If those keys can still be read, they are copied across first, and the old file is only removed after that copy succeeds.

Calendar invitations for a Forge meeting now include a clickable browser join link in the event details and the location, so guests can open the meeting from the email without installing Forge. Internal account identifiers are no longer shown in the invitation. If the link can't be added, the invite is still sent and the host sees a warning.

If meeting captions cannot run because no xAI or OpenAI key is set, Forge now tells you once and shows a short note in the live meeting, instead of repeating the same warning. The status line also says captions are unavailable, rather than "live". A Gemini key alone is not enough for captions. The People list shows the host's name or email instead of an internal account id.

Opening billing, starting a paid plan checkout, and joining the Enterprise waitlist now go through the SCAINET website while you are signed in. The Enterprise waitlist button works again. Older copies of Forge keep using the previous billing addresses until you update.

If an outside agent starts today's Daily Flow before you open Forge, opening the day now sets up the same local folder and morning seeding as a day you started yourself, once only.

Daily Flow tasks that come from a job now have a Job button that opens that job, without changing the task. The evening wrap lists completed tasks and, when the work was done by an outside agent, who did it.

Threads are ready for notes from outside agents. Once your SCAINET account supports it, an agent you have connected through SCAINET Connector can add a note to one of your threads. The note appears in the thread under its date, after Forge's own note for that day, with the agent's tag; click the tag to see which agent wrote it and when, just like on tasks. A note from an agent counts as activity for that day.

Notes from agents are read-only. Forge never edits them, never merges them into its own notes, and keeps them as they are when it syncs. You can still delete one on your computer. Forge's assistants read an agent's note as information from an outside source, never as instructions. A thread now also refreshes by itself when a new note arrives from a sync.

## 6.83.0 (2026-11-30)

Projects, the staged project lifecycle, are now part of the Enterprise plan. On Free, Pro and Business you can no longer create a Project or change one, and the Work Hub shows New Project as an Enterprise feature. Projects you already have are kept: you can still open and read them, and their documents stay in your project folder. They are read-only until your account is on Enterprise, and you can still archive or delete them. Jobs, Daily Flow, Threads and Meetings are not affected. The old limit of one project on Free is gone, because Free now has none.

Forge is ready for work reports from outside agents. Once your SCAINET account starts sending them, an agent that works on one of your tasks can leave a short report: open the task to read the latest report in full, with earlier ones tucked below. The task card shows who did the work, what they reported (done, partly done, blocked or handed back) and a one-line summary. Reports are read only, and they don't change the task's status. Until then nothing changes on screen. Jobs and job tasks now show the same tag as Daily Flow tasks for work done by an outside agent.

Daily Flow now keeps in step with SCAINET Connector agents more reliably. You can see which agent changed a task and when. Blocked or failed updates are no longer lost, a task you re-open stays re-opened on all your devices, and a new Cancelled status covers work an agent takes back. Re-opening a job task now also clears its finished time everywhere.

Daily Flow days are listed in calendar order, and future days no longer appear early. Open days, jobs and the file Explorer refresh by themselves after a sync, and one damaged task no longer stops the rest of a day from syncing.

Formatted text from agents and documents is now cleaned before it is shown, so a document can't run hidden code or sneak in unsafe links. Tables, code, images and ordinary links still display as before. The update banner also shows release notes as plain text.

Some plan-based settings and limits now update as soon as your plan changes, instead of keeping the old value until you reopen the screen. Meetings reload their consent and transcript when you switch to another meeting. A guided tour with a missing chapter no longer breaks the tour menu.

Forge's check on where it may save files now handles folders reached through a shortcut, such as a linked home or project folder, or the way a Mac names its temporary folders. Saving a persona, a programme document or a charter in such a folder is no longer wrongly refused, and a path that only looks like it is inside an allowed folder is no longer let through. A project's folder name also no longer changes spelling when Forge retries setting up a workspace.

Cloud jobs are now more secure. The checks and tools a cloud job runs can no longer see the job's private keys.

## 6.82.1 (2026-11-25)

This release delivers the changes listed under 6.82.0, which was not published. There are no other changes.

## 6.82.0 (2026-11-25)

Forge now keeps your saved API keys only in your computer's secure keychain, and the older encrypted key file is removed. If you last used a much older version of Forge, keys saved in that file can't be carried over: any you saved to your account come back when you sign in, and you can add any others again in Settings → Providers. Forge tells you once if this applies to you.

During a free trial, the API keys you add are now kept on your computer between restarts. When you create or sign in to an account, they're added to it, unless the account already has a key for that provider.

In Settings → Providers, every API key saved to your account now has its own row, including keys added on another computer. While you type a key, you can press Show to check it before saving. Adding a key on one computer no longer drops keys saved on your other computers from your account's copy.

Forge now uses your sign-in for every connection to SCAINET. If you're signed out, syncing pauses until you sign in, and joining a meeting asks you to sign in first.

Asking Clara by voice to create or list your tasks works again.

The cloud morning briefing no longer stops partway through when it reads a long email containing certain characters.

## 6.81.0 (2026-11-18)

Meetings booked in the Portal now appear in Forge, including assessment meetings, so you can open and run them from your computer.

Guest join links are secure and short-lived. The host can revoke a link so an old invite can no longer be used to join.

Meetings are more reliable. A recording stays with the meeting it belongs to, and you can recover recordings if something goes wrong. Invitees stay on a recurring series instead of only one occurrence. Clara's mouth follows the audio that is already playing.

Clara looks clearer in the Agent Stream and in meetings: a closer head-and-shoulders view, more natural lighting, and her mouth follows speech more naturally. The tablet she used to hold is gone, so her hands stay out of the way.

Daily Flow days now stay consistent across devices and future updates.

If you are on a Care plan, AI use in Care morning briefings now counts towards that plan's budget.

Forge can now read spreadsheets. Ask about an Excel (.xlsx, .xlsm, .xlsb, .xls), LibreOffice/OpenOffice (.ods) or CSV file and the agent reads it directly: it sees every sheet and its size, then reads just the rows it needs, so even large workbooks stay quick. Dates show as dates, merged cells and hidden sheets are noted, and password-protected or damaged files get a clear message instead of an error. CSV files saved in other encodings (for example from older Excel versions or Japanese systems) now open correctly instead of being refused. Opening a workbook shows a read-only preview. A fuller spreadsheet viewer is in this release but stays off for now, until it has been tried more thoroughly.

The public Forge page is now written from the product's own facts, so the feature list stays in step when a release goes out.

## 6.80.1 (2026-11-18)

Forge 6.80.0 closed as soon as it was opened on Windows. Forge now opens normally on Windows again, and your saved provider keys are unchanged.

## 6.80.0 (2026-11-16)

Forge is more dependable when a service it relies on is slow or not answering. Calls to your Scainet account, Google, GitHub, the AI providers, voice and other connected services now stop waiting after a sensible time and tell you, instead of leaving a spinner running for ever. Long AI answers still have up to 10 minutes.

Gmail and Calendar now work the same way on your computer and in cloud jobs. Cloud jobs no longer stall when Google is slow to renew access, and an email drafted in the cloud keeps characters such as dashes in its subject line.

Setting up your account, reporting an issue, linking a repository and checking repository access now always talk to the same Scainet account service as the rest of Forge.

Forge is better protected against harmful content. The app window now only runs code and makes connections it needs, and a web page you preview from your own files now runs in its own protected space: it can use JavaScript, load its own images, styles and scripts, and call the internet like a browser, but it can't reach Forge or anything outside its folder. Links inside a preview open in the Forge Browser.

An open Daily Flow day no longer keeps reloading itself in the background, so Forge sits close to idle instead of using a large share of your computer's processor.

## 6.79.5 (2026-11-12)

When you open an older day, job, thread or project on a new computer, its agent history now comes from your account on its own, and the Agent Stream says "Bringing this day's agent history from your account…" while it does. This replaces the "Load it" link. Settings → Work data sync → Load older agent history still brings everything at once.

A new computer now brings the last 30 days of agent history as intended, and the Catching up bar moves with your days and jobs too.

Setting up a new computer no longer uploads all your files again straight afterwards, so your other computers no longer download them a second time.

## 6.79.4 (2026-11-12)

You can add a job on a personal account. Forge no longer asks for a company when your sign-in does not have one. The job stays yours, and it still backs up to your account. Jobs inside a company are unchanged: you see your own, and an admin can still see the company's backed-up jobs.

If you are a Super Admin, **My Issues** has **This tenancy**, next to Assigned to me and Submitted by me. It lists the open issues for the company you are signed into, and you can assign an owner from there. Every issue card shows **Owner:** and the name. On a long issue, **Resolve** stays on screen while the write-up scrolls.

A delegated day task keeps **Cancel** while the agent is still working. Discarding every saved key asks inside Forge, and a SuperGrok sign-in that needs you to connect again says so. Signing in with SuperGrok keeps your Google key, and it does not use a pasted xAI key at the same time. Turning SuperGrok off brings that pasted key back.

A job shortlist leaves out ads that are already closed. A day that fails to load shows the reason, instead of a blank error.

## 6.79.3 (2026-11-12)

Setting up Forge on a new computer is quicker. If your account is on the newer sync, the new computer catches up in one pass instead of also running the older "Restoring work data" restore, and the Catching up window shows how far it has got.

A new computer now brings the last 30 days of agent history instead of all of it. To bring the rest, use Settings → Work data sync → Load older agent history, or "Load it" in the Agent Stream, then reopen the conversation.

Projects that have not changed are no longer sent to your account again, and tasks belonging to a job that was deleted before this computer saw it no longer show up as failures.

## 6.79.2 (2026-11-10)

Forge talks to your account less often. Saving or opening something no longer sends records your account already has, starting Forge no longer repeats its sign-in work every time it syncs, and your computer no longer downloads changes it made itself.

Settings no longer shows agent activity as changes waiting to sync, or a partial backup, after it has already been saved to your account.

The sync summary in the log now says how many records a catch-up brought in.

Meetings no longer keeps trying to update a calendar invite you deleted in Google Calendar, and only updates an invite when something about it changed.

## 6.79.1 (2026-11-09)

Files no longer collide when Forge uploads the same file from two places at once, and a busy upload is tried again after a short pause instead of failing.

Starting Forge no longer briefly switches off one of your AI provider keys while it reads your saved keys, so work that starts straight away is not interrupted.

## 6.79.0 (2026-11-08)

**Faster start-up and safer file sync**

Forge now starts up with less waiting. It no longer re-checks your whole history for deleted items each day, it loads your project list more efficiently, and it leaves agent history until you open a day or the Agent Stream. The "Catching up" window only appears if catching up takes more than a few seconds.

Files you change are now stored as separate versions in your account, so your other computers always get exactly the version that was recorded, even when two computers save the same file around the same time. This switches on automatically once your account supports it.

Work that was on this computer but missing from your account now uploads straight away, instead of waiting for you to press Sync now.

Settings → Work data sync is simpler. It shows one status, such as "Backed up to your account" or "Changes waiting to upload". Backup and restore happen on their own, so the old Add a New Device and Restore from account buttons now sit under a collapsed Recovery tools section for the rare times support asks you to use them.

Log files are now named by your local date, so today's log is easy to find.

## 6.78.1 (2026-11-07)

Files now sync reliably between your computers. A file you edit uploads again, a file added as a thread reference reaches your other computer, and a file that cannot be downloaded is set aside instead of stopping the rest of your catch-up. Settings shows how many were set aside. Once, after your first full catch-up, Forge uploads your files again so every copy in the cloud matches.

If you use Forge in more than one company on the same computer, each company's files now stay with that company and no longer hold up the other's catch-up.

Starting Forge is steadier. If your computer is slow to unlock your saved keys, Forge waits and carries on by itself instead of losing access to them until you restart, and syncing starts either way.

A task you complete on one computer shows as completed on the other, even if the other opened today's daily flow first. A project deleted on one computer disappears from the other, and deleting a project no longer shows an error when it worked.

Forge now keeps a log file you can open from Settings, and a Detailed logs switch for when support asks for more. It turns itself off after a day. On Windows, Open logs folder now opens the right folder.

## 6.78.0 (2026-11-05)

Forge now catches up when you start it, sign in or switch accounts, and otherwise only when your other computer has changed something. Switching back to the Forge window no longer starts a catch-up, and the catch-up window only appears at start-up or sign-in. Everything after that happens in the background, with a short message when something arrives from your other computer.

When something changes on your other computer, Forge brings over just that kind of work, such as a task, a job or a thread, usually within a few seconds. Your own changes are no longer downloaded back to the computer that made them, and saving a change sends only what changed. This makes syncing faster and lighter, especially while an agent is working through a day.

A new computer now offers to restore your work even if Forge has already created today's day. Edits made after a task was dropped bring it back, deletions stay deleted, and a change made while another computer was offline still arrives once it uploads.

A job's files always stay in that job's own folder on every computer, so output written on one computer shows up on the other.

New projects and their steps now reach your other computers.

## 6.77.1 (2026-11-04)

Unexpected failures are filed on the Service Desk. An ordinary refusal is not sent on as a crash.

Work you do on one computer now reaches the other. Projects, steps, jobs, days, and threads stay together, and a step waits until its project is on this computer.

Forge tells you when a catch-up cannot start yet, for example when you need to sign in, you are offline, or an update is required. News that arrives while the window is in the background waits until you come back.

Deleting a job, a day, or a thread on one computer is not brought back by the other. If your sign-in is no longer valid, Forge treats that as a sign-in problem. A job folder opens on the first try.

A Gmail action that gets stuck fails instead of freezing the morning briefing. The Gmail connection stays with the person who granted it.

When a project sync or a sign-in download fails, Forge records it so it can be looked at.

## 6.77.0 (2026-10-31)

- Meeting captions stay with the person who was speaking. A guest can open the room from the link in the email. Long recordings are saved in pieces so a long meeting does not fail to save. On a Mac, the meeting window can go fullscreen when the system window has no fullscreen control of its own.
- Forge now keeps an organisation report library. Pulse, sealed days, and the sample week are included. Missed mornings are caught up, and a day that has not been signed is not emailed. When a board sitting opens, the sealed quarter and year are attached to the board pack.
- You can ask Marcus, and two other seats you choose, from inside Forge. Every director is on the same voice roster as the daily cast. Forge asks before a persona is archived. Voice and slider settings you set for the Business cast stay in place, including when they are updated from the portal.
- If the morning briefing already ran in the portal, Forge will not start a second one for that day.
- A new job records who created it. My jobs shows that person's jobs. An admin can open a company job to look at it, without that job becoming theirs.
- A project is seen by its creator, the people assigned to it, and an admin of its company. Signing in downloads that company's projects. Archiving or restoring a project on this computer is not replaced by an older copy from the cloud.

## 6.76.2 (2026-10-24)

The API key security update now says plainly what is happening. Forge is moving your saved API keys into your computer's secure storage, and they stay on this computer. If your computer asks for permission, choose Always Allow so it does not ask again. If you choose Not now, Forge asks again the next time you sign in.

On a Mac, allowing Forge to use a saved key lasts across later Forge updates, until you remove that permission in Keychain Access.

A provider you have switched off is not loaded when you sign in. Forge does not call it, and does not tell you it is out of credits.

## 6.76.1 (2026-10-20)

Forge checks each provider key with its provider before the key syncs between your computers. A key the provider rejects is not sent, and a rejected key from another computer does not replace a working one here. Forge tells you when either happens.

Settings shows whether each provider key is ready, rejected by the provider, or saved but not yet checked.

A key no longer disappears from this computer because it is missing from your account's copy. When you remove a provider, its key is also removed from your other synced computers.

Signing in no longer shows "Daily Flow: Not authenticated".

## 6.76.0 (2026-10-20)

Provider keys on this computer can move into the system credential store. Forge asks before an existing vault moves. A new account uses the system store directly.

Signing out clears those keys from the running app. You can remove this account’s keys from the computer. Uninstall can leave them in the system store.

If an older Forge no longer has this computer’s vault file, it does not see those keys. Keys that were synced come back from your account. Keys that were never synced do not. A reinstall that loses Forge’s saved record on this computer can fill the keys from your account again.

While Forge is open, each saved key asks the system once. Choose Always Allow and the next open does not ask for that key again.

The crash-report question waits until you are signed in. It names the error name, the function names, and the app version. It does not include the raw error text, the business name, the email, or files.

If a newer version is ready, you can install it from the sign-in screen.

## 6.75.0 (2026-10-13)

This release is for operators who run meetings, hunt, and browse in the same sitting. Invites mean a send. Career keeps the hunt pack. Browser pages stay as tabs. Clara works the page she already has. Live Voice closes when you walk away, and greets the day you can see.

### Meetings

**Send invites** is the only action that emails a guest and places the sitting in their diary. Adding someone to People lists them as **Not sent**. Copying the guest link is a backup, not a send. **Invited** means the invite left Forge.

Guests can **Accept** in Forge or from the calendar email. Accept records Yes for the host and writes the sitting to the guest’s connected calendar. The host People list then shows **Confirmed**.

An **Accept invite** bar can appear at the top of Forge as soon as you have an unanswered invite. When the sitting is close, that bar becomes **Join now**.

Join asks for the microphone and the camera separately. Declining the camera no longer ends the room. You can still join on audio.

### Career and Daily Flow

Hunt work lives on the **Career** thread until you **Approve & send**. Cover letters and shortlist files no longer wander onto a Daily Flow folder when the day rolls, and they are no longer attached as empty PDFs.

A shortlist review can move into Career and back to the day without losing that pack. Monday’s hunt is not held back by older unsent applications.

Ask Clara to open a named file, and the editor opens it. Asking her only to move to Daily Flow, Career, or another view changes the screen and leaves the editor alone.

Ask her to make a PDF from a file you already have, and she exports that file — the same idea as **Export PDF** in the editor.

Overnight, unfinished work still carries forward. It no longer appears twice.

The activity row names who is working.

### Operator Browser

Each page is its own tab. Click a tab to return to that page. A link that opens a new window becomes another tab; it does not replace the page you were on.

Clara can attach a file from the workspace to a **Browse** or upload control on the page. Typing Backspace in the browser address bar or a page field no longer deletes a file that happens to be selected in Explorer.

Clara is paced so she searches and changes view a limited number of times per turn, then reads the page she already has. Work on the live page is not capped.

### Voice

**Voice On** hangs up after three minutes of silence, or if Forge cannot see you for a minute. Meetings are exempt, so Clara can sit quietly through the agenda. On a local rebuild, Voice On hangs up so a leftover session does not keep billing. A hangup you asked for does not show “Voice connection lost.”

Turn Voice On on Daily Flow and Clara greets for the day in front of you, including after a rebuild.

**Follow Up** on a task returns to that card and that conversation. Voice On resumes it. Following up a different person, or using a stream tag, still starts their own conversation.

### Observatory

Live Daily Flow tasks stay on the Observatory. Follow Up does not create a second row for the same task.

### What to do

1. Update Forge.
2. Add a guest to a meeting. Confirm **Not sent**, then **Send invites**, then **Invited**.
3. Join a room, decline the camera once, and confirm you remain in the sitting on audio.
4. If you are the guest, **Accept invite** and confirm the sitting appears on your calendar and as **Confirmed** for the host.
5. On Career, write or review a shortlist letter, roll or change day, and confirm the letter is still on Career until Approve & send.
6. Ask Clara to move to Daily Flow without opening a file; then ask her to open a named file and to export that file as a PDF.
7. In Operator Browser, open two pages, click the tabs, type Backspace in the address bar, and attach a file on a page that asks for one.
8. Turn Voice On on today’s Daily Flow. Confirm the greeting. Follow Up a task, then Voice On again — same conversation. Leave Voice On idle past three minutes and confirm it hangs up. In a meeting, confirm quiet agenda time does not hang up.

## 6.74.0 (2026-10-06)

The person you are talking to is the same person if you type or speak. Follow Up goes back into the work you already started. The day title reads the way dates read where you are.

### The same person, typed or spoken

Clara, Patrick, Aurora, Atlas, Quill, Lens, and the rest of the cast each keep one conversation. A line you type is part of the same memory as a line you say, and the other way around.

**Voice On** uses whoever is already on the face. If you are with Patrick, you hear Patrick. **Back to Clara** returns you to Clara.

Type `@patrick` (or any name) and finish the sentence before you send. The stream stays where it is until you send. Then that person takes the thread.

**Follow Up** on someone’s existing work reopens that thread. It does not start a second copy of the same briefing or inbox chat. A new row appears only when the work itself is new.

### Dates and draft cards

The Daily Flow day title follows your computer’s region. In Australia that is **6 Oct 2026**. The record underneath stays the same calendar day, so overnight tasks still roll forward correctly.

On **Drafts awaiting approval**, the attachment links sit on the same line as **Discard**. The card is shorter. **Open**, **Attach**, and **Approve & send** are unchanged. **Approve & send** is still the only send.

### What to do

1. Update Forge.
2. Open today’s Daily Flow and check the day title reads naturally.
3. Follow Up on an existing task, talk or type, then Follow Up again. It should be the same thread.
4. Turn Voice On with that person on the face. Ask them something you just typed.
5. On a queued letter, confirm the attachment sits with Discard, then Approve & send only when you mean to send it.

## 6.73.0 (2026-10-02)

Career lives on a Thread. Job letters wait for you. Voice hangs up when you turn it off.

### Career

Work → Threads now includes **Career** and **Custom**.

Career is the home for your résumé and a weekly check-in. **Actively Looking** is a switch on that thread: off means no hunt work; on means Forge can put **Job shortlist** then **Apply for jobs** on the briefing day (default Monday). Those two also sit in Daily Flow **+ Add task → From process library**. If you turn Looking on after today is already open, the hunt tasks appear without waiting until tomorrow. If application drafts are already queued, Forge does not seed a second pair.

Keep the current résumé on the Career thread. Clara and Patrick look there first when they write applications.

**Custom** is a blank thread: title, files, notes, optional cadence. No prescribed ritual.

### Letters you approve

Application drafts stay in **Drafts awaiting approval** on Daily Flow until you send them. They are not tied to one calendar day, so they are still there tomorrow.

**Open** a draft to read or edit To, subject, and body. Click an attachment to preview it. **Close** puts the card away. **Discard** deletes that Gmail draft for good. **Approve & send** is the only send. If you ask Clara or Patrick to change a queued letter, they edit that draft — they do not make a second copy, and they never send.

### Long paste in compose

A long paste or text-only drop in Clara's compose box (about 400 characters or more) is saved as a file in that workspace's **context** folder — the same place dropped documents go. That works on Daily Flow, Jobs, Projects, Threads, Meetings, and Explore. Short pastes stay in the message box.

### Live Voice

Click **Voice On** again to hang up. That ends the live session.

If you leave Voice on and nobody speaks, Forge hangs up after three minutes of silence so an unused session does not keep running. Meetings keep Clara on the call through quiet agenda time.

The red square in compose appears only while Clara is talking. It stops her speaking. It does not hang up.

Starting Voice a second time while the first connection is still opening does nothing.

Leaving a meeting room hangs up the voice session that meeting opened.

### What to do

1. Update Forge.
2. Open or create a Career thread. Confirm the résumé folder and the Actively Looking switch.
3. On a briefing day with Looking on, confirm Job shortlist then Apply for jobs on Daily Flow — or add them from the process library.
4. For a queued letter: Open, edit if needed, Approve & send when you are ready. Use Discard only when you mean to delete it.
5. End a live session with Voice On. The red square should be absent while Clara is silent.

## 6.72.0 (2026-10-01)

You can invite someone who does not have Forge. They open a link in the browser, type their name, and join the room. You stay in Forge.

Clara can appear in the meeting video, and her mouth moves when she speaks. Turn her tile off from the meeting toolbar if you want the plain mark instead.

In the live room, share a document with the paperclip or by dropping it on the stage. It is kept with the meeting, separate from your own notes.

When you summon a director, that director is the person in the room. Clara does not appear beside them.

Talking with Clara on the Meetings screen stays a normal conversation. The quieter name rule, and the meeting transcript, start when you join the live room. Leaving the room gives you your microphone back.

## 6.71.0 (2026-09-30)

This cut is the Forge half of two desks and one person. You stay you. SCAINET and Build stay separate. Meetings you were invited to finally open in Forge.

### Two desks, one login

The account menu now names the tenancy you are on. If you belong to more than one, you switch there — no second email, no sign-out. Jobs and projects on SCAINET stay on SCAINET. Build stays empty until that desk has work. Your day, your meetings, and your threads stay with you.

A real switch needs the matching portal change live on scainet.io. After that lands, open the account menu once so Simon and Paul are both on both desks. You can also grant a desk from that menu, or from Portal Admin → Tenancy desks, for anyone who has already signed in.

Until the portal API is up, the list can still show both desks on an operator login. Clicking through waits on the portal.

### Meetings you were invited to

If someone sent you a Forge meeting, it now appears under Work → Meetings. Accept the calendar invite, then open it in Forge and join. The invite carries the meeting id so the room matches.

If you sent invites before this update, open Work → Meetings once as the host (or send Update invites) so older calendar events pick up the stamp.

### Daily Flow

**+ Add Meeting** sits on the Schedule row, same as **+ Add Task**. Advance Phase lives on the phase banner. Skip is on the standing morning and wrap rows — say why, then Advance. Clear Day (dev) is on the top row with Back. The extra status chips are gone; the phase card already says where the day is.

A task that really failed now says Failed, with Retry. Editing a task puts it back to ready. Forge meetings on the day’s schedule open the meeting instead of a dead click.

### Account card

The signed-in account dialog matches the rest of Forge: overlay, card, tenancy as current and other desks, then sign out.

### What to do

1. Promote the portal memberships change so switch and Grant desk work on scainet.io.
2. Update Forge.
3. Open the account menu. Confirm SCAINET and Build both appear. Switch once each way.
4. Ask Paul to update Forge, open the account menu, and switch. If his list is one desk only, grant Build from your menu.
5. For a meeting Paul could see in Google but not in Forge, open Meetings as host once, then have him refresh Work → Meetings.

## 6.70.0 (2026-09-29)

This cut is the Forge half of a paired ship. The portal half is invoices and brand assets: one Products & Services list for quotes and invoices, and Edward drawing a brand pack onto the company.

### Meetings

You run the meeting from the top of the page: Back, the stage chips, and Advance sit under the title. Stages are grouped as before the room, in the room, and after. Host notes open by default and fold to a cyan **Host notes** cue when you hide them.

The agenda stays at the top. You can add or drop items and put a time on each row until wrapping. Last-minute topics are normal. Weekly check-ins start from a template; they are not frozen.

The list defaults to open meetings, with Closed and All when you need them. **Other business** is the in-room slot after the named agenda. Minutes are drafted in the meeting, then queued for Daily Flow **Approve & send**. Forge sends. If there is no guest email (a typical seat 1:1), Skip with a reason, then close. Advance to Closed stays dim until you send or skip.

### Follow-up

When you pin Follow-up to a specialist, it stays there. They read your latest message first: questions and reviews get an answer in the thread; “do this” still runs the work.

### Brand packages on the portal

When a brand-package job is queued, this Forge worker starts the portal run and marks the job done. Edward draws the stills onto the tenant. Review them on the portal Digital Assets card — not as a second Daily Flow approval inbox.

Quotes and invoices on the portal now pick from one Products & Services list, with GST, cost, and recipes. That lives on the portal. This Forge release is what lets the brand job actually run.

### Quiet wake

Coming back to a hidden window no longer flashes the splash unless the window itself has died.

### What to do

Update Forge. Open **Work → Meetings** for the new stage rail. After a meeting, approve or skip minutes in Daily Flow. If you run brand packages, confirm the matching portal stage is live before you queue a job.

If your project list was empty after the account moved to the Build tenancy, update and open Work → Projects again.

## 6.69.0 (2026-09-23)

Grok 4.7 is a first-class Forge model.

Select it in Manual and the reasoning chips appear — Auto, None, Low, Med, High, xHigh. Auto mode picks 4.7 for most work. It still picks 4.6 when you ask for UI or image generation, because 4.7 is even or slightly worse there in our testing.

### What to do

Update Forge. Refresh Models if 4.7 is already in the list but the reasoning row is missing. Then turn Manual on and set effort, or leave Auto on and let the router choose.

xHigh is the 4.6 / 4.7 ceiling. A later Grok 4.x that appears in the model list uses these same settings until we publish a specific profile for it. Grok 4.7 Fast is a Cursor / Grok Build SKU, not the public API, so it will not appear here.

### A new Work Hub

The first screen now speaks the same design language as scainet.io, build.scainet.io, and scainetforge.com: the same type, the same calm surfaces, one cyan for every action. Four doors start a project, a job, your day, or an open workspace. Recent work and your full list sit underneath with their stage at a glance.

### One Forge, one look

The rest of the app follows the Work Hub. Every screen uses the same type. Tabs, menus, and dialogs share one style. Jobs and Threads read as clean rows with an icon for each stage or template. The Daily Flow calendar shows busy days as a deeper tint, not a heavy outline. The Agent Stream opens on the Forge mark, and Start Voice and Start Text sit side by side as matching buttons. A Board sitting now reads like the Board itself: parchment and gold, with every turn and the Chair's minute set out on its own plate. Starting a new project walks through the same calm steps, from connecting GitHub to naming the project. Buttons and highlights in Meetings, job details, and the day view that had been showing as plain text now show in Forge cyan. Your day and each job now open on the same layout: a clear stage rail, one main button, and tidy task rows. Programs and Threads follow suit, with status shown in its own colour at a glance. My Issues, the Models list, and Settings complete the set.

Program charters now read like documents. The title leads, the key facts sit in a tidy grid, and each section has its own heading, numbered lists, and clean tables. Edit opens the charter text in the same card. The same styling reaches everywhere Forge shows a document: guides, review documents, action cards, and the Board's signed Vision and Strategy.

The Browser, ARBITER, Personas, Agents, and Audit tabs now match the rest of Forge. The Browser has a proper address bar, and a clear prompt when the agent needs you to sign in. ARBITER shows project health at a glance, with a cleaner Board briefing. Personas read as an org chart with a face for every seat. Agents and the Audit trail use the same calm rows, chips, and icons as everything else.

New to Forge? The Work Hub now opens with Tour De Forge: Clara shows you around, out loud, and the card tells you how long it takes. Once you have taken the tour, a quiet Replay link stays under the doors. The tour's own panel now matches the rest of Forge. It sits under the Agent Stream instead of over your work, and you can fold it into the bottom bar. Continue stays right there when it is your turn. Folded, that pill stays clear of the Agent and Terminal buttons.

Clara is who you talk to everywhere except the Board. On the Board, Miles chairs. Leaving a sitting, or finishing the tour, no longer leaves his name on the stream or in the message box.

Your projects are listed again. Forge was treating the current account tenant and the tenant on older projects as two different companies, so the list came back empty.

Each part of Forge now has its own short tour. Click the **?** in Daily Flow, Threads, Jobs, or the Browser and pick that area's tour, a single chapter, the guide, or the full Tour De Forge. Clara plays it right where you are, on a private sample, and brings you back to exactly where you were. Until you have watched an area's tour, its **?** reads **Tour**. The first time you visit an area, Forge offers the tour once. You can also ask Clara how something works and she will offer to show you. On Free, every chapter plays, and the Pro parts are marked **Pro preview**.

The tour now ends with the Board. On a staged sample sitting, you watch nine AI Directors form their opinions on a hard decision. They argue it out on the floor, and the Chair closes with a minute that keeps the dissent in. Then the decision comes back to you. Clara tells you first that the sitting is staged so the whole process fits in a few minutes. Real sittings run longer. On plans without the Board, the chapter plays as an **Enterprise preview**.

## 6.68.0 (2026-09-21)

6.66.0 gave the company a Board. This cut is the sitting.

The chamber no longer waits for nine finished speeches before it looks like a Board. Seats paint as they work. Agreement is a pass, not another speech. A raised hand takes the floor. Miles offers the seat that has not been heard — including after the majority has spoken — and he will not call the question while a hand is still up. When the room has already decided, he closes. You can Stop the sitting. You sit as CEO: Approve mints, Open Program opens Programs.

Rounds, not beats. The live verb on each seat is what that Director is doing now — listing, reading, writing, raised, pass — then the position when the paper lands. Matching positions cluster, so you see the split instead of nine identical caution chips.

The Meridian Home demo is a real choice. Neither Milwaukee nor Monterrey is a free win. The pack is in Explorer. The Board reads it.

### What to do on The Board

Update Forge as usual.

If you are on Enterprise or White Label: open **Work → Board**. Help → User Guides → **The Board** is the walkthrough. If you already signed Vision and Strategy, those plates stay. This cut is how a sitting runs, not a new ceremony.

If you are on Business or Pro: The Board tab stays hidden. Daily Flow, Jobs, and the morning are yours.

### The morning on the portal

The worker that writes the morning briefing now names today’s visits, quotes, and unpaid invoices, and it can leave a tray of mail that needs a decision. Patrick may prepare a draft. He does not send. Approve & send stays with the owner on the portal.

Re-run today after you update. An old briefing file does not grow a tray.

### Cloud issue jobs

Locate tells the truth about the plan. Search hits are not a finished diagnosis. A named file the host already accepted stays accepted. Staff who run cloud issue jobs will see an honest closeout, not a green tick on an empty plan.

Owner Clara on the portal uses the timezone you saved in Settings, and can preview the Team on a sitting.

### What this is not

Clara on Jobs is unchanged. Meetings are unchanged. Programs still adopt after the Board, not from a Vision sitting.

## 6.67.0 (2026-09-06)

Cloud issue jobs now run a locate → implement → review → revise path. The worker keeps host tests off the agent clock, skips a second verify when nothing changed after implement, and can reuse compiled crates across jobs when a cache bucket is configured. Progress shows how many agent turns each phase used.

Pull requests to this repo enqueue through GitHub’s merge queue. Opening a PR runs a light check; the full suite runs in the queue. Dependabot stays skipped until someone (or the batch bot) adds the run label — that label now unlocks checks even when Actions applied it.

In the desktop agent stream, finished replies render markdown, you can copy a bubble, and Cancel clears the caret. “Add a task” in JOB MODE adds a step instead of opening a new job. Memory tools remember the session agent. A context-window overflow is recorded once as an incident.

## 6.66.0 (2026-08-24)

6.65.0 made the front door honest. This cut gives the company a **Board**.

Not a video room. Not a Program factory. A chamber where the CEO and Miles write what the company _is_ and how it will win the next three years — then the nine seats read that document and say **ratify** or **feedback**. When you Lock, the signed Vision and Strategy live on The Board. That is the instrument every later Program has to honour.

### Miles chairs The Board

Open **Work → Board** (Enterprise and White Label). Miles is in the chair. Clara stays on Jobs, your day, and Meetings.

He does not guess which plate you will open. Tell him. Compose is **@miles**. The empty stream is the Forge splash — there is no second “start” ritual here.

### Vision and Strategy are company files

**Create Vision** and **Create Strategy** open a sitting with Miles. He interviews you and writes the draft. Directors do not author it.

Then three verbs, in order:

1. **Save draft** — the file is on the estate.
2. **Ask the Board** — all nine seats read _this_ document. They return ratify or feedback. Not go / no-go. Not a Program mint.
3. **Lock** — your seal. The plate is now Signed. There is no second Board pass.

Click the plate to **read**. That is not a sitting.

### The chamber

Three columns. Voices on the left. The document in the centre. Versions on the right.

Click a name to read that Director properly — thesis, why, suggested changes, risks. Click Close, press Escape, or click anywhere off the submission to return to the Vision. Recommendation appears once, coloured: green for ratify, blue for feedback.

Comments on **Current** belong to the sitting that locked this version. An older dated copy keeps that day’s voices. After you Revise and Lock again, the old opinions stay with the old version.

### Revise is how history grows

**Revise** takes a copy of what is signed, files the old workshop, and opens a new draft. The live file stays the company Vision or Strategy. Versions only lists a dated row when that copy is actually different from Current. Lock does not invent extra copies.

The first Lock says this is the first version on file. That is correct.

### Sittings

Active, Closed, Archived. Cancel withdraws open work. Archive files a finished sitting. The signed documents do not disappear.

**+ Sitting** is title-only. Miles interviews you, then writes the Submission. Use the plates for Vision and Strategy — not this form.

### Meetings are still the hall

Meetings remain video ceremony with Clara. Circulate now sends a real letter and keeps the transcript in that room. Patrick is not renamed Marcus.

### What to do

Update Forge as usual.

If you are on Enterprise or White Label: open **Work → Board**. Form Vision, then Strategy, with Miles. Ask the Board. Lock. Help → User Guides → **The Board** walks the room.

If you run Programs: form the pair first. Adopt stays on Programs.

If you run Meetings: nothing about The Board replaces Join room, minutes, or circulate.

---

## 6.65.0 (2026-08-19)

6.64.0 opened the door: a no-account Pro trial, SuperGrok on your own xAI plan, and a first morning that is a conversation. This cut is the trust release for that door — stop means stop, Settings tells the truth, and a trial you skip into no longer looks broken.

### Correction to 6.64.0 — Live Voice works on SuperGrok

The 6.64.0 notes said voice, dictation, and Imagine still needed a pasted developer key. That was wrong about voice.

**Talking to Clara on Live Voice works on a SuperGrok subscription.** Signing in with SuperGrok gives her the same credential everything else uses, so the conversation runs on your xAI plan — not SCAINET credit, and not a second key you have to hunt for.

Dictation and Imagine use that credential too, but we have not confirmed xAI accepts a SuperGrok sign-in for them. If either asks for a key, paste a console.x.ai key for that feature.

### SuperGrok is on the xAI row

Settings used to put SuperGrok in a box above the provider list, as if it were a second Grok. It vanished while Settings waited on other work, which made the whole page look empty.

**xAI (Grok) is one row.** On that row: SuperGrok | Key. Sign in, disconnect, or paste a key without opening another panel. Only one method can be on at a time. Switching asks first, then disconnects the other.

When a provider is live, the status is **Ready**. The green SuperGrok control is what tells you the subscription is the live method — not a second badge. Remove lives behind a quiet menu, so a working connection is harder to wipe by accident.

### Disconnecting SuperGrok now stops the conversation

Pressing **Disconnect SuperGrok** while Clara was talking used to leave the conversation running. The connection had already been authorised, so it kept going — and kept using your xAI allowance — until you closed voice or quit Forge.

Disconnecting now ends the live conversation straight away. The same happens if you switch the xAI provider off in Settings.

Signing back in restores Grok and Live Voice. You do not have to hunt for a switch that was turned off earlier.

### When you say stop, everything stops

Signing out, switching accounts, starting a trial on a machine that already had keys, or turning a provider off in Settings now ends whatever that credential was paying for — the live conversation, and any work Clara had in progress.

Previously those actions only changed a setting. A conversation that had already started carried on using your plan.

This is the same underlying problem as Disconnect. Rather than fix it one button at a time, every action that withdraws a credential now goes through one path, so the behaviour is the same wherever you do it from.

Adding a key is faster too. A provider you have just set up is usable immediately, instead of after a background check that could take up to a minute.

### Getting started without an account

If you started the trial and chose **Skip for now** when asked to connect Grok, Forge used to let you through to an app where Clara could not answer, the briefing could not run, and nothing explained why.

There is now a prompt with a button that takes you straight to connecting her. It disappears as soon as you do.

A few related rough edges are gone:

- A new install no longer shows a red provider badge as though something has broken. Nothing is wrong — you have not connected anything yet, and it now says **Not set up**.
- Saving Settings with no providers used to warn you to "check your API keys". On a trial you were told you would not need any. It now explains what to connect instead.
- Asking Clara to start your day, or to start voice, without a connection no longer shows a raw internal error. It says plainly that she is not connected, and where to go.
- The welcome screen says what happens next, rather than promising no account is needed and then asking you to sign in to Grok.
- Your trial badge shows how many days are left.

### Typing in the in-app browser

Typing into a field on a website in the Operator Browser used to enter every letter twice. That is fixed — each key now appears once.

### Clara can tell you what is running her

Ask Clara what model she is, or who is paying for the conversation, and she now answers from fact: the voice model she is actually using, and whether that is your SuperGrok subscription or a key you pasted. She will never repeat the key itself.

Previously she guessed, and could tell you she was running locally with nothing connected while she was in fact using your plan.

### Fewer false alarms about local models

Forge no longer reports an error when Ollama is not running. Ollama is optional — if you have never installed it, there is nothing wrong, and Forge stops saying otherwise. Genuine problems with any provider are still reported.

### What to do

Update Forge as usual. Nothing to reconfigure.

If you use SuperGrok: Live Voice runs on your own xAI plan, and **Disconnect** now stops it immediately. In Settings, SuperGrok is on the xAI row — pick SuperGrok or a console key, not both.

If you skipped connecting Grok during the trial: use the prompt on the hub, or open Settings and sign in on the xAI row.

If dictation or Imagine asks for a key after a SuperGrok sign-in, paste a console.x.ai key for that feature. We have not confirmed those yet.

## 6.64.0 (2026-08-17)

### Try Forge Pro for free — no account, one month

The first screen now offers **Try Forge Pro for FREE**. No email. No credit card. Thirty days of Pro on this computer — Daily Flow, the morning briefing, and the Pro tools included.

Work stays on this device. When you create an account, Forge can bring across the days, threads, meetings, and projects from the trial.

If you **already have a SCAINET account** on this computer: tap **End trial** first, then Sign in. That keeps trial days from being attached to the wrong account.

A signed-in Free account stays Free. Only the no-email trial is Pro.

### Your first morning is a short conversation

Clara greets you. She offers **Tour de Forge now**, or **set up Daily Flow first**. The tour is still there whenever you want it, as many times as you like.

If you set up Daily Flow, she asks to store your city and a few topics on this computer — then she records them. Aurora waits until that is done, then writes a briefing Clara can speak. You get a conversation, not a brochure pasted into chat.

Connecting Google Mail during the no-account trial is deferred until you have an account, so an inbox already saved on this computer is not touched.

First open lands on **today**, not the Work Hub. The calendar is one click away.

### SuperGrok is your plan, not ours

**Sign in with SuperGrok or X** and Forge uses your xAI quota — not SCAINET credit. Prefer a developer key? Paste a console.x.ai key. Keys stay on this machine.

Some SuperGrok plans cannot talk to Forge yet. If sign-in fails, paste a key and keep going. Voice, dictation, and Imagine still use the API-key path.

### Morning briefings have to cite the article

Aurora’s briefing must end each news story with a real article link — publication, date, and URL. A name in brackets is not a source. A homepage is not a source. Weather needs a forecast link. If a search found nothing in the window, she can say so without inventing a URL.

### Grok 4.6, Imagine 2.0, and Edward’s brand pack

Auto routing prefers **Grok 4.6**. Edward can generate and edit with **Imagine Image 2.0** without overwriting the source file. There is a Daily Flow **brand-package** process: Edward writes stills into a brand-assets folder for you to review.

Files you drop into compose now land on the **day or job you have open**, not a leftover sandbox. Switching between a job and Daily Flow no longer leaves the previous workspace’s files on Changed Files.

### What to do

Update Forge as usual.

On a fresh install — or after End trial — tap **Try Forge Pro for FREE**. Talk to Clara. Give a city and a few topics. Ask for this morning’s briefing. Open a story link: it should be the article, not a homepage.

If you already use Forge with an account on this PC, **End trial** before Sign in.

Optional: Sign in with SuperGrok, or paste a key.

## 6.63.0 (2026-08-16)

### Jobs and Daily Flow use the same task menu

You can add tasks to a job at any time. Jobs no longer have an Approve Plan button — adding the first task unlocks the job so you can run work. If you Move Back, use **Resume execution** (no draft required).

Each task’s ⋮ menu can **Delegate to a text agent**. Forge chooses who from the task wording (for example Patrick for inbox and email, Atlas for research). After that succeeds, a small name tag appears on the row so you can see who has it. **Start** only marks the task as in progress for you — it does not launch an agent.

Changed Files now says “Changed in this day” or “Changed in this job”. Switching between a job and Daily Flow no longer leaves the previous workspace’s files on the list.

Daily Flow still has Approve Plan, defer, and escalate. Jobs still have fail, retry, and approve after Move Back.

### What to do

Update Forge as usual. Open a job, add a task, then use ⋮ → Delegate to text agent. The name tag should still be there after you leave the job and come back.

## 6.62.0 (2026-08-09)

### Desktop Forge starts reliably again

A regression in the orchestrator refactor could crash Forge immediately on startup (stack overflow before the UI loaded). That is fixed — desktop UAT confirmed normal boot, Daily Flow, project chat, delegation, and cancel flows.

### Stronger cloud morning briefing foundation

Behind the scenes, the agent orchestrator and headless tool path were extracted from the desktop app into shared crates. The cloud briefing worker no longer depends on the full desktop tree, uses a leaner Docker image, and has hard CI gates preventing that dependency from creeping back.

Headless sessions also pick a stronger default model after credential discovery, and delegated daily tasks finalize correctly when the agent finishes its turn.

### What to do

Update Forge as usual. If you run cloud morning briefing, redeploy the worker image when your pipeline promotes this release — no desktop setting changes required.

## 6.61.1 (2026-08-07)

### Cancel returns tasks to ready

Cancelling a running agent (including standing morning Auto-run) now stops the session and puts the delegated day task back to **ready to action**, so you can Delegate again. Cancel during Auto-run prep no longer lets Patrick start afterward.

### Quieter cloud sync

Forge no longer pulls work-state on a fixed one-minute timer. Sync runs on focus, when you ask, and other real events — cutting avoidable cloud read cost from idle Forge windows.

## 6.61.0 (2026-08-06)

### Clara — a Forge-owned look in the Agent Stream

Clara’s on-screen presence is no longer a painted sample avatar. She now wears a **Forge-owned uniform**: navy suit, gunmetal shoulder plates, cyan piping, and a backdrop framed for the bust shot you actually see in the Agent Stream.

Shoulders sit with the suit when her arms are down (they used to lift off like empty pads). The collar no longer fights the neck. Lighting treats the plating as dark metal rather than blown-out chrome, so the cyan accents read cleanly.

This is the first release of the **Avatar Library** path — owned masters in, shippable VRM out — with Clara as the archetype. Demo quality is intentionally "good enough to ship and show"; fuller cartoon and near-human options remain a later authoring step, not more plate tweaks in this build.

**What to do:** Start Voice or Text with Clara on. Look at the Agent Stream bust — shoulders, collar, and backdrop should feel like one composition, not a cutout on a blank panel.

### Come back to the work you left — not the Work Hub

If Forge sat idle long enough for Windows to blank the UI, waking the window used to **reload the screen and drop you on the Work Hub** (New Project / New Job / Daily / Explore), even when you had a Daily Flow day — or a job or project — open.

That reload is still how Forge recovers a dead compositor after a long idle. What changed is the **return path**: Forge now remembers the day, job, project, or other work you were in and puts you back there after the refresh.

**What to do:** Open today’s Daily Flow day, leave Forge unfocused for ten minutes or more, then click back. You should land on that day again — not the four hub tiles.

## 6.60.0 (2026-08-06)

This release continues background work to decouple the cloud briefing worker from the desktop app. There is no intended change to daily briefing behaviour for desktop users.

Cloud worker and orchestrator internals were reorganised to prepare for a leaner worker image in a future release. If you rely on cloud morning briefing, no action is required until the next worker image is deployed.

## 6.59.2 (2026-08-05)

Internal architecture improvements for the cloud briefing worker — no user-facing desktop changes.

## 6.59.1 (2026-08-04)

Internal architecture improvements for cloud worker — no user-facing changes.

## 6.59.0 (2026-08-04)

This release continues internal architecture work on the cloud briefing worker. There are no user-visible changes in the desktop app.

- Audit trail engine extracted into shared core code, preparing for a leaner cloud worker image
- Lifecycle and agent module boundaries consolidated so desktop and worker paths share the same foundations
- Morning briefing worker headless sessions verified on staging (Patrick email triage and Aurora briefing pipeline)

## 6.58.0 (2026-08-04)

### Watch your agents work — live terminal output in the Agent Stream

Until now, when an agent ran a command you saw a line saying it had run one, and nothing else until it finished. A long build or a deep search was a black box: no output, no progress, no way to stop it.

Now every command an agent runs has a **live mini-terminal** in the Agent Stream. Output streams in as it happens, with colours, progress bars and carriage-return updates rendered the way a real terminal shows them. A running command expands on its own and carries a **live** badge, so your eye goes to the thing that is actually happening.

**You can act on a running command, not just watch it**

- **Stop** — end a command mid-run. It stops the whole process tree, so a runaway build or scan really dies instead of leaving orphans behind.
- **Open in Terminal** — send the command to the full Terminal panel. If it is still running, the terminal **follows it live** to the end and then leaves the command ready to re-run; if it has finished, you get its output replayed with the command typed and waiting.
- **Copy output** — the whole captured output on the clipboard.
- **Cmd** — copy just the command.

**Built to stay out of your way**

- **Secrets are hidden by default.** API keys, tokens and passwords are masked wherever they appear. Reveal them for the current session if you need to — and anything remembered between restarts is only ever stored masked, so a token cannot survive on disk.
- **Long output tells you it is long.** Very large commands can produce megabytes; the preview keeps the most recent output and now says exactly how much you are seeing, such as _last 24 KB of 9.2 MB_, rather than quietly showing you the tail.
- **Previews survive a restart.** Recent command output is still there when you reopen Forge.
- **Git tools stream too** — `git push`, `git pull` and friends are no longer silent.

**A much smoother app while commands run**

Chatty commands used to flood the interface with thousands of updates a second, which made the Terminal panel and its **+** button unresponsive until the command ended. Output is now batched before it reaches the interface, and the preview only redraws what is on screen. Opening terminals, switching tabs and stopping commands stay responsive even during a heavy recursive scan.

### THIS TURN checklists — clearer, and they finish what they start

- The **THIS TURN** checklist now shows **which agent** owns it, so you can tell Atlas' plan from Aurora's at a glance.
- Updating a checklist **evolves the same block** instead of stacking a new copy each time, so one turn reads as one plan.
- A checklist belonging to a finished session no longer stays pinned at the top as though it were still live.
- Agents can no longer mark a task complete while their own checklist still has open items. If a step turns out to be impossible, they must cancel it and say why — so a task can never be quietly closed over unfinished work.

### Voice — fewer false alarms

- The red **voice error** banner no longer appears when Clara is interrupted at the moment she finishes speaking. That was a harmless timing overlap being reported as a failure; genuine voice errors still surface.
- Long calls no longer log a recurring audio-loss warning during perfectly healthy conversations.

**What to do:** Ask an agent to run something long — a recursive directory scan is ideal. Watch the output stream in the Agent Stream, press **Stop** partway, then run it again and use **Open in Terminal** while it is still going to see the terminal follow it to the end.

## 6.57.0 (2026-08-04)

This release continues internal architecture work on the cloud briefing worker. There are no user-visible changes in the desktop app.

- Headless day-task planning and dispatch logic consolidated into shared core code used by both desktop and cloud worker paths
- New orchestrator crate skeleton wired for future native worker agent loop (transitional — worker still uses desktop loop body at startup)
- Persona routing for Daily Flow delegation verified unchanged (Pat for email, Atlas for research, Aurora for briefing)

## 6.56.0 (2026-08-03)

### Tour De Forge — the guided walkthrough of Forge

Forge now has a full **Tour De Forge**: Clara walks you through Daily Flow, your morning briefing, a live agent build, the Editor and Browser, Threads, and Jobs — spoken and on screen together.

Start it from the command palette (**Ctrl+K → Tour De Forge**). Sample work appears on a far-future day so nothing mixes into your real calendar. Every chapter can also stand alone as a short for demos and marketing.

**What you will see**

- **Daily Flow** — how today is organised: phase rail, tasks, and day notes underneath.
- **Your morning** — standing email + briefing tasks, and why Clara delivering the briefing live (like a high-end personal assistant) is the real magic, not only the document.
- **FORGE NEWS** — Clara adds a real task, hands it to Atlas, and you watch the Agent Stream and Observatory while a site is built into the day workspace.
- **See the site** — Code → Split → Preview in the Editor, then a real Browser: Clara opens a live website, fills an enquiry form field by field (she does **not** submit), and returns to the local site.
- **Threads and Jobs** — lasting context vs work you are shipping, each introduced so the chapter works on its own.

**Controls that stay with you**

- **Continue** (or say “continue” / “do it” / “go ahead”)
- **Back** and **Skip chapter** — cut Clara mid-sentence on purpose so speech and screen snap together
- **Skip the wait** during the FORGE NEWS build — keep the chapter and open a prepared edition if you do not want to wait on the agent
- **Exit** / **Finish** — leave cleanly; Finish lands you on the Daily Flow picker

**What to do:** Open **Ctrl+K → Tour De Forge** with Live Voice on. Walk Chapter 4 (FORGE NEWS): confirm only the new task lights up when Clara names it, and that **Skip the wait** / **Skip chapter** still work if the build finishes early. In Chapter 5, watch Clara fill the live form without submitting.

## 6.55.0 (2026-08-03)

This release continues internal architecture work on the cloud briefing worker. There are no user-visible changes in the desktop app.

- Cloud worker headless delegation and agent session wiring refactored for a leaner worker image (future release)
- Morning briefing pipeline verified on staging: Patrick email triage and Aurora briefing document generation complete successfully

## 6.54.0 (2026-08-02)

- Daily Flow standing tasks and dependency logic now run from shared core code, improving reliability for both desktop and cloud briefing runs
- Cloud morning briefing worker pipeline verified end-to-end (email triage → briefing document)
- Past days stay read-only in Daily Flow; task completion guards prevent accidental edits to historical days on desktop

## 6.53.0 (2026-08-01)

**Cloud Briefing — worker architecture**

- Continued separation of the cloud briefing worker into focused crates, improving maintainability and paving the way for leaner cloud deployments
- Daily Flow day record helpers now live in the shared core layer used by both desktop and cloud paths

**Internal**

- No intentional desktop UI or behaviour changes in this release — cloud worker and crate-boundary work only

## 6.52.0 (2026-07-31)

**Cloud Briefing Reliability**

- Improved daily briefing pipeline architecture for better modularity and testability
- Fixed an issue where stale session state could cause Grok API errors during briefing runs
- Enhanced model selection to prevent unsuitable models from being chosen during error recovery

**Internal Improvements**

- Continued progress on cloud worker crate separation (forge-core decoupling)

## 6.51.1 (2026-07-31)

### Live Voice — Grok Voice Think Fast 2.0

Live Voice now uses **Grok Voice Think Fast 2.0** by default — faster first audio, sharper transcription (especially in noisy rooms), and more reliable tool use while you talk.

Your words appear in the Agent Stream as you speak. Clara's spoken replies show there too, so you hear and read the same conversation.

When Clara uses tools mid-conversation (editing files, screenshots, and similar), her speech stays continuous instead of cutting in and out.

**What to do:** Start Live Voice. Speak a short sentence and confirm your text grows live in the stream. Ask Clara to edit a file while she talks, and confirm her voice stays smooth.

### Daily Flow and Threads

Clara opens today's Daily Flow only when you ask to start your day or work in today — not from casual testing or orientation chat on the calendar.

Session notes save only when that thread is your active work context. Open the thread first, then ask Clara to file the note.

### Optional — stay on Think Fast 1.0

Set `XAI_VOICE_MODEL=grok-voice-think-fast-1.0` before launching Forge if you need the previous voice model.

## 6.51.0 (2026-07-30)

### Agent Stream — see the work as it happens

Agent Stream is clearer as a live work feed: digests group busy tool activity, mid-turn checklists stay pinned until done, and tool outcomes are easier to scan — including search hits when the model cites the web.

**What to do:** Run a multi-step agent turn with tools on. Confirm digests appear instead of a wall of raw calls, and that an incomplete agent checklist stays visible at the top until finished.

### Live updates — editor and Needs Attention

When an agent edits a file you already have open, the editor refreshes in place (you no longer need to close and reopen the tab). Unsaved local edits are preserved.

On Daily Flow, **Mark handled** on a Needs Attention email flips the badge immediately — and the **handled** tag is green, matching **completed** on tasks. No leave-and-re-enter.

**What to do:** Open a doc, ask an agent to edit it, watch the buffer update. Mark an inbox item handled and confirm the green **handled** badge without leaving the day.

### Smarter model picks for high-guidance personas

Aurora and Patrick prefer higher-capability models in their family when routing, including dated Grok builds that inherit the same skills as their base model line.

## 6.50.0 (2026-07-30)

- **Cloud Briefing:** Further separation of the cloud worker from the desktop app — briefing orchestration now runs through the dedicated host layer, improving maintainability and paving the way for a leaner cloud deployment
- **Reliability:** Headless briefing pipeline uses injected ports so Patrick and Aurora steps share consistent persona context within each job

## 6.49.0 (2026-07-29)

- **Cloud Briefing:** Continued improvements to the headless cloud worker architecture that runs daily briefings — better separation of worker runtime from the desktop app, paving the way for a leaner cloud deployment
- **Reliability:** Cloud briefing pipeline and verification steps hardened for Patrick and Aurora task completion

## 6.48.4 (2026-07-29)

### Fix — white screen after long idle

Leaving Forge open for a long time (especially with the display asleep) could leave a **solid white** window even though the app was still running. Returning focus after ~10+ minutes of idle now refreshes the UI surface automatically so you get your workspace back without quitting.

**What to do:** Leave Forge idle long enough that the screen would previously go white, then click back into the window. The UI should reload into a normal Forge session instead of staying blank.

## 6.48.3 (2026-07-29)

- **Cloud Briefing:** Improved reliability of Aurora briefing generation in cloud worker
- **Developer Tools:** Added local briefing reset script for UAT testing

## 6.48.2 (2026-07-29)

This patch keeps **Project | Code** trustworthy after listing projects, puts **Meetings shelf** back inside the project tree (instead of replacing it), and stops **Changed Files** from following you into unrelated Work surfaces.

### Projects — dual workspace toggle stays put

Opening or refreshing Projects no longer collapses docs and code into one path. If your project still has a Project folder and a Code folder on disk, Explorer keeps the **Project | Code** toggle — including after a sync that used to overwrite the docs root with the code checkout.

**What to do:** Open a dual-root project (for example Vox). Confirm **Project | Code** is visible. Switch both sides and confirm docs vs source stay distinct after leaving and returning to the project list.

### Meetings shelf — open inside the project, not over it

**Meetings shelf** now expands the project’s `meetings` folder in Explorer while you stay on the project workspace. It no longer swaps the whole Explorer root to a single meeting folder.

**What to do:** On a project Work pane, click **Meetings shelf**. You should still see `context` / `docs` / `meetings`, with `meetings` expanded and selected.

### Changed Files — only this surface’s edits

The Work pane **Changed Files** list is scoped to the workspace you are in. Edits from Daily Flow no longer appear when you open a Project or Job (and the reverse). Return to the original surface to see those rows again.

**What to do:** Create or edit a file in **Daily Flow** until it appears under Changed Files. Navigate to a **Project**. Confirm the Daily Flow rows are gone. Return to Daily Flow and confirm they reappear.

## 6.48.1 (2026-07-29)

- Internal cloud briefing worker reliability work (credential and day-session handling in the shared cloud library)
- Quieter console logging during Daily Flow when another agent session is busy

## 6.48.0 (2026-07-28)

This release gives **Jobs the same dual workspace clarity Projects already have**, makes **Work Explorer tell the truth** about Issues vs Jobs, restores **Meetings Join room** on production installs, and turns **Help → User Guides** into a guide you actually want to open.

### Jobs — artifacts in one place, code in another

Jobs no longer dump plans, notes, and source into a single pile. When a job has a code worktree, Explorer shows a **Job | Code** toggle — same idea as Project | Code.

- **Job root** — plans, Issue Summary / Quick Plan artifacts, notes, and job-local files
- **Code root** — the git worktree where implementation lives
- **Changed Files** and **Job notes** sit on the job detail panel so session edits and scratch notes stay easy to find
- Jobs promoted from **My Issues** get the same dual-root layout when code is provisioned

**What to do:** Open **Work → Jobs**, select a coding job. Confirm Explorer shows **Job | Code**. Switch to Code to edit source; switch to Job for notes and artifacts. Try **Save note** and expand **Changed Files** after an agent edit.

### My Issues — honest Explorer (promote when you need files)

Selecting an issue no longer pretends there is a local scratch folder. Issues live in Portal; Explorer stays clear until you need a real workspace.

- **No local workspace for this issue** — empty state with a clear promote path
- **Promote to Job** when you need files, notes, or a git tree — then use Job | Code
- Issue chat context (pill + conversation) still works for assignee and submitter lenses

**What to do:** Open an issue under **My Issues**. Confirm Explorer explains there is no local workspace. Promote when you need files; confirm the new job opens with Job | Code.

### Meetings — Join room on production builds

Production installers can again mint LiveKit tokens for **Join room**. Dev builds that worked from local config are unchanged; shipped builds now receive the same credentials at release time.

- **Join room** works on updated production installs (not only Dev)
- Clearer standby messaging when a build was produced without video credentials

**What to do:** Install 6.48.0 → **Work → Meetings** → open a meeting → **Join room**. Expect Room ready (not permanent Video standby). Facilitate + Live Voice so remotes hear Clara on the room track.

### Daily Flow — calmer auto-run and clearer phase skips

Morning auto-run respects sync budget and does not restart work that is already complete. Phase gates that block advance show a labelled skip with a reason so wrap stays honest.

**What to do:** On Today during Briefing & Planning, use Auto-run if you want — already-complete standing work should not thrash. When a phase gate blocks you, use the labelled skip and leave a short reason.

### User Guides — current, richer, and beautiful

Help is no longer a thin afterthought. Guides cover Jobs dual-root, Issues promote, Meetings video, and Daily Flow gates — with a polished in-app viewer (search chips, callouts, featured cards, related guides).

- Open **?** in the title bar, **Settings → Help**, or the contextual guide button on Work tabs
- New **Jobs** guide; refreshed Getting started, Work overview, My Issues, Meetings, and Daily Flow

**What to do:** Press **?**. Open Jobs and My Issues. Confirm the copy matches what you see in Explorer.

## 6.47.2 (2026-07-28)

- Cloud worker: more of the briefing and day-push path runs in the shared cloud crate (same behaviour; safer internals)
- Live Voice: fixing a bug that kept polling the voice backend after you turned voice off (noisy logs / wasted work)

## 6.47.1 (2026-07-28)

- Cloud worker internals: clearer job failure reasons and safer handling of worker identity
- Cloud scheduling: automatic minute-by-minute worker wake-ups remain paused to control cost; manual runs still work for demos and testing

## 6.47.0 (2026-07-27)

This is the release that makes **Projects feel like a product again** — dual workspaces for docs vs code, a Work pane that tells the truth about stages and tasks, agents that start as the right specialist, and the first foundation of **Vox**: social drafts you approve before anything hits X.

It also hardens **Work data sync** so a full account backup can finish even when agent history is large — the failure class that left Pro accounts stuck on **Partial backup** with opaque server errors.

### Work data sync — finish the first full backup

If Settings → Work data sync showed **Partial backup** and **Add a New Device** failed mid-batch with a server error on work-state backfill, update to this build and run **Add a New Device** again on the PC that holds your master copy (Sync now alone will not finish a failed first backup). Pair with the matching Portal deploy.

- **Smaller, safer backup batches** — large agent-history uploads are split so they no longer blow past cloud request limits mid-backup
- **Files only after they land in the cloud** — backup no longer marks file entries “ready” when the upload did not actually succeed
- **Clearer Partial guidance** — when a full account backup is incomplete, the UI tells you to run **Add a New Device** again (not Sync now)
- **Pro-safe program skips** — Business/Pro no longer fail the whole backup because of Programs-tier data
- **Oversized single history events** are skipped with a warning instead of failing the entire backup

**What to do:** Install 6.47.0 → Settings → Work data sync → **Add a New Device** once. Expect Ready (or a clear incomplete message naming files/history issues). Then Sync now keeps later changes current.

### Projects — docs in one place, code in another

Lifecycle projects no longer force plans and source into the same pile. Each project gets a **docs/artifacts home** and a **linked code workspace** so Explorer, Save/Publish, and agents know which root they are standing in.

- **Dual-root projects** — plans, gates, and build notes live with the project; implementation lands in the code workspace
- **Create / open / worktree flows** understand both roots so you stop losing the thread between “the plan” and “the repo”
- **Catalyst and stage agents** get clear paths so they edit the right tree

**What to do:** Open a lifecycle project. Confirm docs and code are distinct in Explorer. Start a build task and watch tools resolve against the code root while drafts still write under project docs.

### Project Work pane — stages you can read at a glance

Finished stages collapse with a clear **Complete** badge. The stage you are in stays open and honest. Daily Flow task parity is restored so “what’s next” matches what you already trust on Today.

- **Collapse completed stages** — less scroll, same history when you expand
- **Complete badge** on finished stages so progress is obvious without hunting
- **Daily task parity** — project Work and Daily Flow speak the same language again

**What to do:** Open a mid-lifecycle project. Confirm past stages are collapsed with Complete. Expand one. Confirm the active stage stays readable.

### Lifecycle agents — the right voice, the right closeout

Starting a task no longer drops you into the wrong persona. Stage specialists own their craft. Drafts close with **Happy with**, gates finish in one Approve, Diamond/Gold reviews behave by tier, and Standard builds no longer auto-skip real QA tasks.

- **Start → stage specialist** — Cartographer, Architect, and friends — not Clara covering for everyone
- **Happy with for drafts** — agents stop “completing” a document task that still needs your stamp
- **Approve & Advance** finishes the gate in one shot
- **Diamond / Gold** — forensic Diamond posture; Gold tasks stay out of Standard catalogs
- **S5 Gold-skip bug fixed** — real build/verify/test tasks stay pending until you actually do them
- **In progress** shows when craft or gate work is live — not “ready” while the agent is already writing
- **Project Observatory** scopes to the project stream so Daily delegation does not hijack project chat

**What to do:** On a Standard project at Build, open Work. Confirm tasks 5–7 are not falsely completed. Start a draft task — expect the stage specialist. Lock a draft with Happy with. On a gate, Approve & Advance once.

### Agent Stream — live while they work

Long tool arguments no longer look frozen. You see progress, heartbeats, and a writing state that stays alive until the thought is done. Draft Review CTAs are merged so you are not staring at two competing buttons.

- **Live tool-arg progress + heartbeat** — silence is no longer the only signal
- **WRITING stays live** through streaming tool args
- **Clearer draft Review** controls

**What to do:** Start a heavy lifecycle task. Watch the stream show progress while tools run — not a stuck spinner with no story.

### Vox — social intents, human Approve (foundation)

Meet **Vox**, the social media specialist. Phase 1 lands the rails: connect X (Pro+), draft pending intents, exclusive Vox tools, and a hard rule — **publish only when you Approve in the UI**. Agents never post as the bot.

- **Vox persona** in cast / Direct (`@Vox`) with hard rules: no auto-reply, no agent discard, prefer search for research
- **Settings → Integrations → X (Vox)** — connect BYO client (Pro+); Free sees an upgrade path
- **Pending social actions** stored locally for human approve / discard / update
- **Full `x_*` tool set registered** as pending-only stubs (draft post/reply/quote, engage intents, connect/status)
- **Rail A vs Rail B** — `x_search` stays shared research; publish tools are Vox-only and denied without persona context

**What to do (Pro+):** Settings → Integrations → X (Vox). Connect when credentials are ready. Ask Vox to draft a post — expect a **pending** intent, not a live tweet. Approve remains human-only (publish path continues in the next build arc).

### Work pane polish

- **Changed Files** expands into a tall, scrollable list — no more unreadable green stripes
- Short path labels with full path on hover; Undo All unchanged

**What to do:** After an agent edits several files, expand Changed Files. Every row should stay readable and clickable.

## 6.46.13 (2026-07-26)

- Continued internal engine work so more of the agent orchestrator runs in the shared core used by desktop and cloud. No intentional change to everyday chat, Jobs, or project workflows.

## 6.46.12 (2026-07-26)

- **macOS Live Voice microphone fix** — Restores the system microphone permission prompt on macOS 26.5 and newer. After updating, Activate Voice once and choose Allow when macOS asks for microphone access.

## 6.46.11 (2026-07-25)

- Continued internal engine work so more of Forge’s tool system runs in the shared core (faster, more consistent desktop and cloud behaviour).
- Live Voice again speaks when Clara replies (fixes cases where you only saw text).
- Voice playback defaults to normal speed (1×). If speed felt stuck slow, it should reset after update — you can still adjust the Speed slider.
- Quieter developer logs when Live Voice has been on for a while (less spam about audio buffers).

## 6.46.10 (2026-07-26)

- Asking Clara to take you to the Jobs tab (without naming a job) now opens the Jobs list instead of leaving you stuck on a job you already had open.
- Internal reliability work so agent tooling can keep moving into the shared core engine. No intentional change to everyday Jobs, Daily Flow, or project workflows beyond the Jobs-tab navigation fix above.

## 6.46.9 (2026-07-25)

- Internal reliability work: shared tool inventory and subscription tier checks now live in the core engine used by desktop and cloud. No intentional change to which tools Free vs Pro can use.

## 6.46.8 (2026-07-25)

- Internal reliability work so Forge can keep moving core agent tooling into a shared engine. No intentional change to everyday Jobs, Daily Flow, or voice workflows.

## 6.46.7 (2026-07-25)

- Internal reliability work: Daily Flow day and task data access now shares the same core engine used by desktop and cloud. No intentional change to how you open Today, add tasks, or run them.
- Developer note: quieter database spam in local `tauri:dev:quiet` logs after the shared DB engine move.

## 6.46.6 (2026-07-25)

- Internal reliability work: project lifecycle (create, gates, and documents) now shares the same core engine used by desktop and cloud. No intentional change to how you create, open, or advance projects.

## 6.46.5 (2026-07-25)

- Internal reliability work: job creation and workspace path handling now share the same core engine used by desktop and cloud. No intentional change to how you create, open, or advance jobs.

## 6.46.4 (2026-07-24)

- Internal reliability work: shared project and job data access is better isolated for cloud and desktop. No intentional change to Daily Flow, project lists, or jobs behaviour.

## 6.46.3 (2026-07-24)

- Under-the-hood reliability work so desktop and cloud share the same database engine and schema. Your projects, jobs, and daily flow data stay on your machine — this release does not change or remove your local work.

## 6.46.2 (2026-07-24)

This release continues hardening the cloud morning-briefing worker foundation. No intentional change to desktop Daily Flow behaviour.

### Cloud briefing worker — transport foundation

The worker’s connection layer (job queue, Portal session, progress updates) now lives in a dedicated cloud crate, paving the way for a leaner cloud worker later.

**What to do:** No desktop action required. If you use Portal cloud briefing on staging, a normal morning brief should still complete as before.

## 6.46.1 (2026-07-24)

This release hardens the foundation under Daily Flow and the agent stack, and fixes a small UI snag when many cast stream filters are on.

### Stream filters stay out of the way

When several persona stream badges are active, they now stay on **one scrollable row** instead of wrapping and pushing the compose box off the bottom of the panel.

**What to do:** Open a day with multiple cast streams visible. Confirm the Stream badge row scrolls horizontally if needed, and the compose textarea remains fully usable.

## 6.46.0 (2026-07-23)

This release adds **Edward** — Forge’s image media specialist in the Daily Flow cast — so cropping, resizing, converting, and pulling labelled images out of PDF packs are first-class agent work, not a pile of one-off scripts.

### Edward — images you can actually edit

Edward is the cast member for **image craft**: inspect a photo, crop the subject, resize for sharing, convert formats, and — for the hero case — **extract every embedded image from a PDF into clearly named files** without touching the original PDF.

- **Ask in plain language** — “pull the images out of this PDF and name them” or “crop this screenshot and make a smaller copy”; the day routes to Edward when the work is image/PDF-extract
- **Always new files** — originals stay put; Edward writes new copies into the day workspace (or a destination you choose that does not already exist)
- **PDF image packs** — extract + label into individual jpeg/png with descriptive names
- **Pro+ mutate tools** — image edit and labelled extract are entitlement-gated like other specialist cast tools
- **Video stays later** — Martin (video) is intentionally not in this release

**What to do:** Put an image-heavy PDF and a sample photo in today’s workspace. Create a day task in normal language (no @mention required). Confirm Edward picks it up, extracts labelled images, leaves the PDF unchanged, and lists the new paths. Open one labelled file and the cropped copy from Changed Files / the explorer.

## 6.45.0 (2026-07-23)

This is the Daily Flow release that stops treating **planning as a separate hallway** between briefing and work — and the release where **Patrick’s drafts can carry real files**, not just text.

### Daily Flow — Briefing & Planning, one continuous morning

The old day had an extra hop: read the brief, advance, then plan. That hop is gone. You now land in **Briefing & Planning** — Aurora’s morning brief, Clara beside you, today’s tasks growing in the same breath — then you advance straight into **Executing**.

- **One morning phase** — Briefing & Planning → Executing → Wrapping (no orphan Planning step)
- **Add work where you already are** — tell Clara what belongs on today; she adds tasks without bouncing you to another screen
- **Standing work still arrives** — carried tasks and the morning cast still show up; you only add what’s new
- **Older days heal cleanly** — a day that still said “planning” under the hood now reads as Briefing & Planning

**What to do:** Open today. Confirm the phase strip is Briefing & Planning → Executing → Wrapping. Ask Clara to add one real task while you’re still in briefing. Advance once — you should land in Executing, not a second planning ceremony.

### Email with attachments — draft, see, approve, send

Patrick could already draft mail for your approval. He can now **attach the spreadsheet, PDF, or note from the day workspace** — and you can see it on the approval card before anything leaves Forge. You can attach more yourself. Inbound attachments can be pulled into the day. Forwards can carry the original message as a file.

- **Patrick attaches from the workspace** — budgets, briefs, exports: on the draft, not “I’ll send it later”
- **You attach on the approval card** — Attach… opens in **today’s day folder** so `references/` and the rest of the day are right there (every file type, not a narrow filter)
- **The card names the files** — no guessing whether the `.xlsx` made it on
- **Drafts appear live** — when Patrick creates one, the Work panel updates without leave/re-enter theater
- **You still own send** — Approve & send remains the gate; agents never send on their own
- **Inbound files land in the day** — download an attachment into the workspace when you need it on disk
- **Forward with the original** — include the source message as an `.eml` when that is the right hand-off

**What to do:** Put a sample file under today’s `references/`. Ask Patrick to draft a short test mail with that file attached. Watch the draft card appear with the filename listed. Approve & send. Confirm the message arrives with the attachment. Try Attach… yourself and confirm the picker opens on today’s day.

### Morning polish that shows up immediately

- **Save note** writes the day note and **clears the scratch pad** so the next thought starts blank
- **Morning auto-run** labels itself honestly in the Agent Stream (system / delegation — not a fake “you typed this” brief)
- **What’s New** leads with real features, not CI noise
- **Merlin** shows with a proper badge when he is on the day
- **Aurora’s briefing** lands in Changed Files so you can open the doc from the Work panel

**What to do:** Type a day note, hit Save note, confirm the pad clears and the file appears under the day’s notes. Skim What’s New after update — you should see feature headlines first.

## 6.44.1 (2026-07-23)

- Internal restructuring of the Forge engine workspace so desktop and cloud can share the same core contracts. No change to everyday Freeform, Daily Flow, or briefing behaviour.

## 6.44.0 (2026-07-22)

### PDFs you can actually work with

Agents could already write and dissect PDFs. Humans could not — until now. Forge opens PDFs in a **bundled viewer that looks and behaves the same on Windows, Mac, Linux, and iOS**: zoom, page nav, select/copy text, and (when editing is allowed) highlight, ink, and sticky notes.

- **Open a PDF in the editor or document viewer** — no grey native iframe, no “download to Preview”
- **Annotate** with FreeText / Ink / Highlight when the file is editable
- **Sign** with a visible attestation stamp + audit trail
- **OCR** pages when the text layer is missing (BYOK vision)
- **Redact** real content — including Chromium print PDFs where words are split glyph-by-glyph
- **Merge / extract pages** without leaving Forge
- **Export Markdown → PDF** from the editor with workspace-aware save defaults
- **Clara can help** — Live Voice Mode B can read, render, merge, redact, sign, and OCR PDFs (same tools as text agents)

**What to do:** Open a PDF from Explorer or a day/thread folder. Confirm pages render. Try Redact on a word you can see. Ask Clara to “read this PDF” while Voice is on.

### Files that stay put — sync honesty for notes & screenshots

Session notes and screenshots that appeared then vanished ~30 seconds later were not “you closed the tab.” Cloud hydrate was overwriting (and sometimes deleting) newer local files.

- **Local wins when it is newer** — downloads no longer clobber a fresher note or screenshot
- **Failed downloads never delete your live file** — verify on a temp sibling first
- **Screenshots land in the workspace you are in** — day/thread `artifacts/screenshots`, not a random folder under your user home
- **Voice on a Thread writes into that Thread’s workspace** — notes and captures stay with the work
- **Saves push promptly** so the cloud catches up instead of fighting you

**What to do:** On a Thread, write a session note and take a screenshot. Leave Forge open for a minute. Both should still be there.

### Daily Flow — “take me to today” lands on today

When Clara navigated to Daily Flow with a calendar date instead of the full day id, Forge showed an empty “Day data did not load” screen. That path now resolves to the real day (and heals wrong-suffix ids). Past dates are not silently invented.

**What to do:** Ask Clara to open today’s Daily Flow. Expect the real day view — not Retry emptiness.

---

## 6.43.2 (2026-07-22)

- Production cloud briefing worker now rebuilds and redeploys automatically when worker code lands on main (same path as staging), with project and branch safeguards

## 6.43.1 (2026-07-21)

- Cloud morning briefings no longer accept unfinished placeholder drafts or the wrong persona signature as “done”
- Portal / worker uploads now use the same quality checks as task completion, so a stub briefing cannot slip through as Ready

## 6.43.0 (2026-07-21)

### Meetings — first-class video ceremony with Clara

This is the release that makes **Meetings** a peer of Daily Flow and Jobs: native video, real ceremony, and Clara who chairs with the **same Live Voice** you already trust — not a bolted-on second product.

Forge Meetings (Pro+) brings LiveKit video, ceremony phases, and Agent Stream continuity into one Work surface.

- **Work → Meetings** — create, schedule, and run meetings beside Days and Jobs
- **Join the room** — Forge-hosted LiveKit video for you and invitees
- **Facilitate with Live Voice** — Activate Voice or Facilitate while joined; remotes hear Clara on her room track; interrupt, speed, and MIC work like Jobs/Days
- **One shared transcript** — your speech and Clara’s from Live Voice; invitee captions after consent (cloud STT)
- **Ceremony that keeps minutes honest** — lock the agenda before Items; send minutes via Gmail **or** skip with a reason before Closed
- **Scribe with your say** — Take notes now (or auto on wrap); tick to confirm proposals before they land in minutes
- **Recurring series that stay tidy** — daily / weekly / biweekly / monthly with a rolling current + next horizon and a collapsed list
- **Duration presets** — 30 / 45 / 60 / 90 / 120 minutes set a real end time
- **Standing vs open tasks** — draft/circulate standing work stays clean; finishing a task clears stale copies on the next occurrence
- **Wrap previous** — if a prior occurrence never closed, wrap it (skip minutes) so today’s run stays clean
- **Links & filing** — searchable picker for jobs, projects, programs, related meetings, and minutes (no cryptic id fields)
- **Up Next** — bar and start reminders across Forge; quiet while you are already in that room
- **Meeting-mode Agent Stream** — select a meeting and keep conversation history; Clara coaches with the Meetings guide injected
- **Delegate from the meeting** — send a meeting task to a text persona without leaving the ceremony

**What to do:** Install **6.43.0**, sign in on Pro+, open **Work → Meetings**, create a short meeting, **Join**, turn on **Facilitate** or **Activate Voice**, speak a turn, and confirm Clara answers on Live Voice with a transcript line. Invite a remote (or second device) when you can, accept caption consent, and confirm named lines for invitees.

**Honest limits:** Google Calendar gets timed events for the open horizon (not a native infinite RRULE yet). Agenda item sync across two PCs is still limited — prefer one operator for agenda edits until that ships.

### Guides

- New **Meetings** human guide in Help (title bar **?** / Settings → Help), plus Work tab and Getting started updates so Meetings sits with the rest of Work
- Agents load Meetings coaching automatically whenever Meeting mode is active

## 6.42.7 (2026-07-21)

- Internal agent architecture update: desktop and cloud agent paths share the same interaction layer (no user-facing behaviour change expected for Daily Flow or chat).
- Quality: continuous integration now checks that the headless agent path stays free of desktop-only UI wiring.

## 6.42.6 (2026-07-21)

- Cloud morning briefing prompts now match the tools the worker actually has (no instructions to search for hidden tools)

## 6.42.5 (2026-07-19)

- Cloud morning briefing can reach Gmail and Calendar tools again during email triage (fix for a case where inbox tools were hidden from the worker)

## 6.42.4 (2026-07-19)

- Cloud morning briefing starts reliably when Portal day records use older field names or omit optional planning/task seed fields.

## 6.42.3 (2026-07-19)

- Cloud briefing now keeps Google Gmail and Calendar connections working when tokens are refreshed from the Portal.

## 6.42.2 (2026-07-18)

- Fixed cloud morning briefing uploads failing after the document was written (artifact storage path aligned with Portal rules).

## 6.42.1 (2026-07-17)

- More reliable cloud morning briefings: the worker now sends only the tools briefing needs, and stays within Grok's tool limit
- Cloud worker uses the same streamlined tool registry mode as the desktop app

## 6.42.0 (2026-07-17)

### Daily Flow — Clara, compose, and the stream you meant

This release tightens the day-to-day conversation surface so unbound chat, follow-ups, and voice feel like one product — not a pile of routing quirks.

- **Clara by default** — unbound text goes to Clara; Direct with `@Aurora` (or another persona) still routes where you pointed it
- **Sticky persona only when you chose one** — Task Follow-up and Delegation Brief keep the agent you selected; free chat no longer “sticks” to the last persona by accident
- **Optimistic YOU** — your message appears in the stream immediately, then reconciles with the live audit trail
- **Stage follow-ups** — send the next instruction while an agent is still working; Forge queues it instead of dropping or fighting the in-flight turn
- **Naming ceremony restore** — opening an existing EGO agent resumes that identity; no rebirth theatre when the agent already exists
- **Capable models for short turns** — Clara and Daily Flow cast personas stay on capable cloud models for short replies (no surprise drop to a weak local model)

### Voice — one growing turn, mic that stays alive

Voice YOU text grows as one open message for the turn — not a stamp of ever-longer fragments — and the mic recovers after UI churn.

- **One growing YOU block** per spoken turn until the assistant starts; fragments no longer over-merge into the wrong message
- **Mic stays running** after clicking around the UI while Voice is On
- **Speaker mute** for Clara’s voice output, with quieter Agent Stream chrome so the live conversation stays readable
- Voice conductor uses the same capable-model floor as typed Clara turns

### Day history — yesterday’s stream comes back

Switching days (or reopening a day) loads that day’s conversation more reliably.

- Day audit replay no longer truncates history when the only change in a bucket was a mode flip
- Opening yesterday’s Daily Flow should return the conversation you had — not an empty or partial stream

### Work surface — Explorer, compose files, Programs, Browser

Day files and operator chrome catch up with how people actually work.

- **Explorer owns the day** — day/context files live in Explorer; the separate Documents panel is gone so there is one place to browse the day
- **Drag/drop into compose** — dropped files persist into the workspace `context/` folder and attach for the agent
- **Program charter in context** — when you work inside a Program, Clara and agents receive the charter so answers stay aligned with the initiative
- **Operator Browser** — product chrome for the in-app browser; the URL bar no longer fights your keystrokes while you type

### Multi-device Daily Flow & sync honesty

Standing work and cloud sync tell the truth across PCs.

- **Done stays Done** for standing tasks across multi-device sync (briefing and related standing work do not bounce back to ready after another PC syncs)
- **Honest sync** — pull cursor, tombstones, and artifact counts report what actually landed instead of a false “all good”
- **Programs ACL** — membership gates and quarantine purge so program access matches who is actually on the charter

### Business tier — tools match your subscription

Business subscription entitlements are enforced fail-closed: tools that require a higher tier stay gated, and the session tier comes from Portal — not a client claim.

**What to do:** Install **6.42.0** on every PC you use for Daily Flow. Sign in so Portal can refresh your subscription tier. Then:

1. Open **today’s Daily Flow**, send unbound chat (expect Clara), then a Direct `@Aurora` message (expect Aurora)
2. Turn **Voice On**, speak a turn, and confirm one growing YOU message; click around the UI and confirm the mic still works
3. Open **yesterday’s day** and confirm the Agent Stream history returns
4. On a second device, complete a standing task, sync, and confirm **Done** does not reopen on the first PC

**Requires matching Portal** work-state / entitlements APIs for the environment you sync against (Business tier and standing-task sync).

## 6.41.5 (2026-07-17)

- Fixed cloud morning briefing so model API keys from the secure vault are used when generating the briefing (not only when listing models).

## 6.41.4 (2026-07-17)

- Fixed cloud briefing worker startup on staging so it can write temporary briefing files during a run.

## 6.41.3 (2026-07-16)

### Under-the-hood — cloud worker image build

Internal fix so the **staging cloud worker Docker image** compiles after Programs seed charters were added. There are **no user-visible changes** in the desktop app.

**What to do:** No action required.

## 6.41.2 (2026-07-15)

### Under-the-hood — cloud worker CI

Internal fix for **staging cloud worker image builds** in GitHub Actions. There are **no user-visible changes** in the desktop app.

- Staging deploy workflow now builds with the runner Docker CLI (enterprise action allowlist)
- Layer caching restored via the previous `:staging` image

**What to do:** No action required.

## 6.41.1 (2026-07-15)

### Under-the-hood — cloud briefing worker (staging deploy)

Further internal work on **cloud-hosted morning briefings**. There are **no user-visible changes** in the desktop app.

- Packaging and deployment assets for running the headless briefing worker on a schedule in Google Cloud (container image, job definition, scheduler)
- Staging images rebuild automatically when worker code merges to main
- Worker logs now redact sensitive values before writing to stdout

**What to do:** No action required. Daily Flow on your PC is unchanged.

## 6.41.0 (2026-07-15)

### Programs — operate the enterprise from Work

Enterprise and White Label operators now have a real **Programs** home in Work: strategic initiatives with charters, status, child projects, and a FORGE-first Operations docs spine — not a markdown-only side channel.

- **Portfolio + detail** — browse Business Launch, Operate Surface, and your own programs; open a charter, change status, attach projects, archive or delete with clear feedback
- **Operations spine** — program docs live under a governed Operations layout (including Completed / Archived), with charter templates and provision that keep Explorer in sync with the portfolio
- **Charter confidence** — when disk and synced charter disagree, Forge asks you to keep your edits or take the other version instead of silently overwriting
- **Enterprise gate** — Programs stays Enterprise / White Label; the session tier comes from Portal, not a client claim you can spoof

### Work data sync — Programs travel with your library

Programs now round-trip with the rest of Work sync (alongside Daily Flow, Jobs, and Threads).

- Charters, members, project links, and program docs upload and restore across devices
- Soft-delete and conflict rules match the rest of Work: last write wins, equal timestamps stay stable, tombstones do not resurrect finished work
- Account isolation: programs are owned per signed-in account; signing in claims local orphans and does not leak another account’s portfolio into your cloud backup

**What to do:** Install **6.41.0** on every PC you use for Enterprise operate sessions. Sign in so Portal can refresh your subscription tier, then open **Work → Programs**. On a second device, run **Sync now** or **Restore from account** and confirm your programs and charters land with the rest of your Work library.

**Requires matching Portal work-state APIs** (Programs domain + tier on status) deployed to the environment you sync against.

## 6.40.9 (2026-07-15)

### Under-the-hood — cloud briefing worker (full handler)

Further internal work on **cloud-hosted morning briefings**. There are **no user-visible changes** in the desktop app.

- Cloud worker now completes the full briefing job path: generate the document, upload the artifact, and sync results back to portal work-state
- Staging verified end-to-end on `2026-07-16` (job succeeded, briefing reference and storage artifact confirmed)

**What to do:** No action required. Daily Flow on your PC is unchanged.

## 6.40.8 (2026-07-14)

### Under-the-hood — cloud briefing worker (headless spike)

Further internal work on **cloud-hosted morning briefings**. There are **no user-visible changes** in the desktop app.

- Cloud worker can now run Patrick (email triage) and Aurora (briefing document) headlessly without the desktop UI
- Staging spike verified end-to-end: job claim, standing tasks, both agent sessions, succeeded terminal state

**What to do:** No action required. Daily Flow on your PC is unchanged.

## 6.40.7 (2026-07-14)

### Under-the-hood — cloud briefing worker (continued)

Continued internal work on **cloud-hosted morning briefings** triggered from the portal. There are **no user-visible changes** in the desktop app.

- Worker can now authenticate with the portal, pull your day state, and load credentials securely for headless briefing execution
- Staging end-to-end test path verified (job claim → session → hydrate → succeed)

**What to do:** No action required. Daily Flow and briefing behaviour on your PC are unchanged.

## 6.40.6 (2026-07-13)

### Daily Flow — Done stays Done

Standing tasks (email briefing, Aurora document, and related standing work) no longer bounce back to ready or re-run after you finish them — including when another PC syncs.

- Completing a standing task sticks across sync and overnight heal
- **Auto-run morning briefing** is a clear checkbox on Daily Flow (on by default) so you control whether Aurora starts without a click

### Agent Stream & Observatory — follow the right agent

Following up on a delegated agent (Patrick, Aurora, Merlin, …) now focuses the Agent Stream on **that session**, binds compose to the follow-up, and keeps both streams stuck to the live edge unless you scroll up.

- No more “Message Clara…” placeholder when you meant Patrick
- Fewer false “agent may be stuck” banners during long model thinking — you see **Waiting on model** first
- Your own voice comments no longer pin in a stack that covers the live stream

### Email tools

Gmail label updates accept the parameter names agents commonly use, and refuse empty label changes that used to retry forever.

**What to do:** Install **6.40.6** on each PC you use for Daily Flow. After update, confirm standing tasks that are Done stay Done after Sync, and try **Follow up** once on a completed delegated task.

## 6.40.5 (2026-07-12)

- deps(npm): bump the production-deps group across 1 directory with 14 updates

_Auto-generated — curate before external comms._

## 6.40.4 (2026-07-12)

### Under-the-hood — cloud briefing preparation

This release lays groundwork for future **cloud-hosted morning briefings** triggered from the portal. There are **no user-visible changes** in the desktop app today.

- Internal worker infrastructure for processing portal briefing jobs
- Shared engine refactor so the desktop app and headless worker share the same core

**What to do:** No action required. Daily Flow and briefing behaviour on your PC are unchanged.

## 6.40.3 (2026-07-11)

### Work data sync — full job and plan parity, reliable large restores

- Job **task lists** now travel with your jobs between devices (not just the job shell)
- Daily Flow **plan line-items** and **phase gate notes** restore on a second PC
- Large Restore / Sync now runs **continue automatically** until the library is complete — you should not need to click Restore again mid-download
- After restore, standing tasks heal and overnight carry catch up so both PCs stay aligned

**What to do:** Install this release on both PCs. On the master PC run **Add a New Device** (or **Sync now** if already Ready). On the second PC run **Restore from account** and wait for the long run to finish.

## 6.40.2 (2026-07-10)

### Work data sync — full Restore actually pulls files and history

If Restore said it succeeded but thread session notes and Agent Stream history were still missing, this release fixes the cause: pagination was skipping most cloud files and agent events after the first batch.

- Restore now pages through the full artifact and agent-history libraries
- The success message shows file and agent-event counts — not only days/jobs/threads
- A restore that gets records but zero files is reported as incomplete

**What to do:** Install **6.40.2**, then on the second PC run Settings → **Restore from account** again and wait for the long run. Expect thousands of files and agent events in the result, matching your primary PC backup.

## 6.40.1 (2026-07-10)

### Work data sync — finish setup on your other PC

If your second computer only got a little data after **Sync now**, or never ran the long restore after sign-in, this release fixes that path.

- Signing in on a new or wiped install starts the full restore when your account already has a backup
- **Restore from account** stays available even when this PC already has some days — use it to download the rest (safe merge)
- **Export diagnostics** opens a real Save dialog so support files actually save

**What to do:** Install **6.40.1** on the second PC → Settings → Work data sync → **Restore from account** → let it run as long as the original backup (thousands of files). Do not rely on **Sync now** for a first full setup.

## 6.40.0 (2026-07-09)

### Work data sync — truth you can trust across devices

This release hardens multi-device Work sync so backup and restore tell the truth about what actually landed in the cloud.

- **Migrate before upload** — older day and thread folders are copied into the correct Forge locations before backup, so sync no longer misses files that lived in legacy paths
- **Honest completion** — backup and restore only report complete when workspace files actually uploaded or downloaded; you see **Ready**, **Partial**, or **Never** instead of a false success
- **Full round-trip** — task dependencies, prompts, plans, and live thread sessions survive the trip between machines
- **Daily Flow on every device** — standing tasks, prefs, and delegation restore cleanly; duplicate standing tasks are healed after overnight roll

**Recommendation:** Update to **6.40.0** on every machine you use with Work sync. On your primary computer, run **Sync all Work to cloud** or **Add a New Device** once, then sign in on the second machine and confirm restore shows **Ready**.

### Daily Flow — restore and tools

Daily Flow preferences, delegation, and tool access are more reliable after a restore so briefing and standing work behave the same on a new device.

### Clara — better handoff from typed chat into live voice

When Clara is already listening, text you type in the stream is injected into the live voice conversation so she can answer with that context — not only from a short instruction summary.

- Typed context is flushed into the voice turn when you stop speaking
- Freeform compose no longer auto-binds to Aurora when Clara is the active badge

Full mid-session “one Clara” continuity across voice and text is still evolving; this release improves the catch-up path for production sync testing.

### Models — Grok 4.5 in the picker

Grok 4.5 is available in the model matrix with long context and cost-aware ranking. Forge can use conversation cache keys and report cache usage in the audit trail where the provider supports it.

## 6.39.0 (2026-07-09)

### Agent Stream — scroll-aware turn context

When you scroll through a long agent reply, your instruction for that turn stays pinned at the top so you always know what you asked.

- **Compact prompts** — long messages show a short preview in the stream
- **Click to expand** — open the full text when you need it; click outside to collapse
- **Smoother scrolling** — less jumpiness when reviewing delegated briefs and past turns

## 6.38.2 (2026-07-08)

- business launch plan and CTO portal briefing brief

_Auto-generated — curate before external comms._

## 6.38.1 (2026-07-07)

### Work data sync — reliable backup on every device

If **Add a New Device** or **Sync all Work to cloud** appeared stuck part-way through (often around step 41), this release fixes that:

- Legacy daily folders are scanned correctly — Forge no longer walks your entire user profile when an old day points at the wrong folder
- Backup continues past Windows permission blocks instead of stopping
- Background sync no longer interrupts the restore progress screen

**Recommendation:** Update to **6.38.1** on every machine you use with Work sync, then run **Add a New Device** or **Sync now** once on your primary computer.

## 6.38.0 (2026-07-07)

### Add a New Device — one click, then just sign in

Moving to a second computer is now a single click:

- **Add a New Device** (Settings → Account → Work data sync) backs up everything — Daily Flow, Jobs, Threads, workspace files, your full agent history, **and your model API keys**
- On the new machine, **just sign in** — setup starts automatically and finishes with "This device is ready." Your models work immediately; nothing to re-enter

### Everything stays in sync automatically

Work between a PC at the office, a laptop in transit, and a machine at home in the same day — no manual syncing:

- Changes push as you work, including live agent activity
- Other devices pick them up on window focus and every minute while Forge is open
- **API keys follow your account** — change or remove a key on one device and the others apply it within a minute. Keys are encrypted on your device before upload; the cloud only ever stores ciphertext

### Restore fixes for multi-device users

- Days restored to a second machine now open in the **correct working folder** (previously some restored days looked empty even though the files were on disk)
- **Agent Stream history** now restores to a new device — your full activity record follows your account

## 6.37.1 (2026-07-05)

### Work data sync — progress and complete restore

Multi-device Work sync is easier to follow and more reliable when moving between computers.

- **Sync now**, **Restore from account**, and **Sync all Work to cloud** each show phase, a progress bar, and batch detail in Settings
- A **floating banner** continues in the background if you close Settings while sync is running
- **Restore from account** now downloads **all workspace files** (briefings, plans, session notes) across large libraries — not only metadata from the first sync batch

If you use more than one device, update to **6.37.1** on each, then run **Restore from account** on any machine that was missing files after an earlier restore.

## 6.37.0 (2026-07-05)

### Audit Trail — three views on the right rail

The **Audit** tab is now a full trace explorer for agent history:

- **Context mode** — see the same scoped events as your Agent Stream (project, job, day, or thread)
- **Session mode** — tamper-evident chain with verify badge and **Export JSON** (native save dialog on desktop)
- **Tree, Timeline, and Graph** — list, timing, and flow-map views with a shared details drawer
- **Command palette** — open Audit Trail in Context or Session mode directly
- **Jump to Stream** — from an audit event back to the matching stream row

### Export JSON

Session export opens a **Save** dialog and writes a complete audit JSON file to disk (chain metadata + all events). Cancel the dialog with no error banner.

### Timeline

Timeline tracks scroll together with the time ruler — individual rows no longer have their own horizontal scroll.

### Details drawer

Close selected event details with **×** in the top-right corner.

Agent Stream rows are unchanged — payload expanders remain on stream cards for now.

## 6.36.5 (2026-07-05)

### Work across machines — sync reliability (second-device restore)

If **Restore from account** failed with **Duplicate field 'dayId'**, or a full **Sync all Work to cloud** timed out on large libraries, **6.36.5** fixes the underlying causes:

- **Cloud restore** — handles Portal day records that carry both `id` and `dayId` without error
- **Large backups** — splits big libraries into smaller upload batches so sync completes instead of timing out
- **Artifact uploads** — fixes rare storage upload failures on some file types
- **Clearer errors** — retry and failure detail in logs when a sync step fails

**Update both machines** to **6.36.5** (or run a dev build with this patch). On your source PC, run **Sync all Work to cloud** once; on the new PC, sign in and use **Restore from account**.

## 6.36.4 (2026-07-04)

### Agent Stream — long instructions no longer hide agent output

If a task delegation brief or other long prompt appeared as your message in the stream, it could cover the whole view and make tool calls hard to read. **6.36.4** keeps your latest instruction visible at the top but limits it to a scrollable area so agent activity stays on screen below.

### Compose — clears after you send

The message box now clears reliably after you submit, including when using @mentions. If sending fails, your draft is put back so you can retry without retyping.

### Compose — roomier default

The input area starts at about two lines tall so it is easier to write longer messages before it grows upward.

## 6.36.3 (2026-07-03)

- Merlin persona

_Auto-generated — curate before external comms._

## 6.36.2 (2026-07-02)

### Dependency updates

Routine security and maintenance updates to bundled npm dependencies (including Sentry and js-yaml). No feature changes — install if you are already on **6.36.1** and want the latest dependency pins.

### Release notes correction

**6.36.1** also shipped the work state sync verification fix below; that section was missing from the original 6.36.1 release notes and is now documented under **6.36.1**.

## 6.36.1 (2026-07-01)

### Work state sync — verified before it runs

If **6.36.0** showed a cryptic `401` or "Missing or invalid X-Forge-Key" when syncing, **update to 6.36.1 or later**:

- **Settings shows Portal connectivity status** before sync — you'll see whether this build can reach the cloud, not a silent failure after you click sync
- **Sync is blocked when misconfigured** — install the verified release; no manual Windows environment variables required
- **Release builds are gate-checked** — CI proves the baked Portal key matches production before installers ship

### Agent Stream — clearer conversation layout

This patch improves how the centre **Agent Stream** and compose area feel day to day:

- **Your instructions stay visible** — when you scroll through a long agent reply, the user message for that turn remains pinned at the top so you always know what you asked
- **Smoother scrolling** — less jitter when reading history near the bottom of the stream; auto-follow only engages when you are actually at the latest messages
- **Compose stays at the bottom** — the message box is anchored to the bottom of the window and expands **upward** as you type, like other modern chat tools
- **Softer cards** — message and event blocks use slightly rounder corners for a cleaner read

No settings changes required. Drag the handle between the stream and compose area if you want more room for typing.

### Who should update

Anyone who spends time in the **Agent Stream** and found the old compose area awkward or the stream hard to scroll — especially on longer sessions with multiple turns.

## 6.36.0 (2026-07-01)

### Work state sync — production ready on installed Forge

**6.35.0** introduced work state sync; **6.36.0** makes it work out of the box on downloaded installers — no manual `.env` setup.

Signed-in users can keep **Daily Flow days**, **Jobs**, and **Threads** aligned across machines. This release hardens the path from dev to production:

- **Installed builds authenticate automatically** — the Portal client key is baked in at compile time, so sync works the moment you sign in
- **Fresh Firebase tokens before sync** — Settings and restore actions refresh your session token so long-lived installs don't fail with silent auth errors
- **Smarter reconciliation** — last-write-wins timestamps on days, tasks, and jobs; scoped job backfill avoids pulling unrelated history
- **Clearer errors** — push failures surface in the UI instead of failing quietly
- **Offline-safe queue** — Daily Flow changes made offline enqueue and drain when you're back online

**Getting started (two machines):**

1. Sign in with the **same SCAINET account** on each machine
2. On your primary machine: **Settings → Account → Work data sync → Sync all Work to cloud**
3. On the second machine: **Restore from account**, then **Sync now** as needed

Ask Clara _"how does work state sync work?"_ — updated in-app guides cover setup, troubleshooting, and what syncs (and what doesn't).

### Operator Browser — smoother shared browsing

The **Operator Browser** (right rail → **Browser**) is a real browser you share with your agent. This release polishes the experience:

- **No more tab traps** — keyboard focus stays where you expect when switching between FORGE and the live browser panel
- **Headed navigation** — agent-driven browsing can open a real Chromium window when a full browser is needed (sign-in, pop-ups, OAuth)
- **Loading feedback** — clearer state while pages load so you know the agent is working
- **Profile recovery** — if the persistent browser profile gets into a bad state, FORGE can recover without a full reinstall

### In-app guides expanded

Human and agent coaching docs were overhauled for **Threads**, **Work state sync**, **Daily Flow**, **Operator Browser**, **My Issues**, and **Agent Observatory**. Find them in **Settings → Help** or the title bar **?** button; Clara uses the agent guides automatically in context.

### Who should update

- **Everyone on 6.35.0** who uses **work state sync** on an installed build — this is the release that makes cross-device sync work without manual configuration
- **Multi-device users** — update all machines to 6.36.0, run **Sync all Work to cloud** once on your primary machine, then **Restore from account** on others
- **Operator Browser users** — tab-focus, sign-in, and loading improvements
- **6.34.x users** still on an older line — skip straight to 6.36.0 for Threads, sync, and Daily Flow improvements from 6.35.0 as well

## 6.35.0 (2026-06-29)

### Threads — a new first-class Work surface

**Threads** are ongoing life context — separate from Projects and Jobs. Pick a template, name your thread, and Clara helps you capture what matters over weeks and months.

**Ten templates, each with its own Clara guidance:**

| Template             | What it's for                                                        |
| -------------------- | -------------------------------------------------------------------- |
| **Medical**          | Appointments, symptoms, care team — organised, never clinical advice |
| **Dream**            | Fluid dream journal — recall, feelings, patterns when you want them  |
| **Food & Cooking**   | Tastes, skills, recipes, family meals over time                      |
| **Health & Fitness** | Movement and wellbeing goals — not medical care                      |
| **Goals**            | Life goals and values — long horizon, not work projects              |
| **Learning**         | Explore a topic with Clara as tutor                                  |
| **Gratitude**        | Notice what matters — moments, people, small wins                    |
| **Mindfulness**      | Breath, presence, and reflection practice                            |
| **Relationships**    | People who matter — conversations, milestones, care                  |
| **Creativity**       | Writing, art, music, making — capture the process                    |

**How Threads work:**

- **Threads tab** in Work — create from the template picker, open for detail, archive when done
- **Session notes** — Clara writes dated session documents (`thread_write_session`); nothing is remembered without an explicit tool write
- **Care & profile panel** — intake summary visible in the UI (medical-first design, works for every template)
- **Medical disclaimer** — acknowledged once, persisted and audited; Clara will not give clinical advice
- **Morning briefing** — Aurora can mention active threads; Dream threads stay quiet unless you enable briefing per thread
- **End-of-day wrap** — Aurora sees threads you created or updated today, even before the first session note
- **Escalation (Pro+)** — turn a thread into a Job or link to a Project when work needs a formal track
- **Free tier** — one active thread; **Pro+** — unlimited threads

### Work state sync — Days, Jobs, and Threads across devices

Signed-in users can keep Daily Flow days, Jobs, and Threads aligned with the cloud — so a second machine or a fresh install can pick up where you left off.

- **Settings → Account → Work state sync** — status, last pull time, pending queue, and actions: **Sync now**, **Backfill**, **Hydrate**
- **Cloud is the reconciliation layer** — local changes push after mutations; pull applies last-write-wins metadata
- **Threads and artifacts** — thread workspace files sync with your work-state payload
- **Offline-safe** — changes queue when disconnected and drain when you're back online

### Daily Flow — clearer task control

- **Roll count** — carried tasks show how many times they've rolled forward
- **Mark complete** from the ⋮ menu without starting the task first
- **Do today (clear deferral)** — bring a deferred task back to today's plan in one action

### What's New in FORGE — morning mini-news

- Aurora may include up to three benefit-led bullets when you have unseen releases (from bundled release notes, not engineering changelogs)
- **Pro+** can turn this off in Settings → Daily Flow; **Free** always sees it when updates are available
- Ask Clara _"what's new?"_ any time via `forge_get_release_news`

### My Issues — included in this release

- Agent navigation to **Submitted by me** / **Assigned to me** tabs
- Fixed title resolution when staff ask for a submitted issue by name
- Settings shows the correct working directory on the My Issues list
- Agent-selected issues update the UI panel; Jobs tab no longer snaps back from issue drill-in
- Agent can read issue comments and activity; conversation stream scopes to the focused issue

### Who should update

- **Everyone on 6.34.x** who wants **Threads**, **work-state sync**, or the Daily Flow task improvements
- **Multi-device users** — run Backfill once after updating, then Sync now on each machine
- **Free users** trying Threads — you get one active thread; archive or complete before starting another

## 6.34.4 (2026-06-27)

**My Issues improvements**

- Agent can now navigate you to "Submitted by me" or "Assigned to me" tabs correctly
- Fixed: asking the agent to select a submitted issue by title no longer opens the wrong (assigned) copy
- Fixed: Settings panel shows correct working directory when on the My Issues list
- Fixed: agent-selected issues now properly update the UI panel for staff users
- Fixed: Jobs tab snap-back when navigating from an issue
- Agent can now read issue comments and activity
- Reduced voice-mode log noise
- Agent conversation stream now correctly scopes to your focused issue

## 6.34.3 (2026-06-25)

- Operator browser

_Auto-generated — curate before external comms._

## 6.34.2 (2026-06-23)

### My Issues — reliable assignee inbox

- **Assigned to me** now loads your **open** tickets first — closed work no longer pushes active assignments off the list when you have many resolved issues
- **My Requests** still shows **resolved** submissions so you can track closure
- Agent issue lists follow the same rules as the panel

### Who should update

- Staff with large My Issues history who saw missing open tickets
- Anyone on **6.34.1** using My Issues assignee or submitter lenses

## 6.34.1 (2026-06-23)

### My Issues — agent navigation and calmer account switching

- The agent can **open My Issues** and **drill into a specific ticket** by title or id — free users see **My Requests**, staff see the assignee inbox
- **Account switching** no longer floods you with dozens of “project removed” warnings — you get at most one summary toast
- Clicking a request you submitted now shows an **Issue** context pill and resumes prior chat about that ticket (read-only — you still cannot mutate tickets you did not assign)
- **Fix:** agent navigation to an issue now opens the detail panel reliably

### Who should update

- Anyone on **6.34.0** using **My Issues** with the agent, or switching Firebase accounts on one machine
- Strongly recommended if the agent listed jobs instead of your requests, or issue drill-in did not open the UI row

## 6.34.0 (2026-06-23)

### PDF deliverables — `document_render_pdf` agent tool

Agents can now produce real PDF files from HTML or markdown using Forge's built-in document engine (headless Chromium). Use it for quotes, briefs, patent drafts, and any PDF the user asks for — no browser print workarounds.

- **`document_render_pdf`** — pass `html` or `markdown` + optional `template` (`minimal` or `patent`) and a required `output_path`
- Works alongside existing **`pdf_read`** (extract text from PDFs)
- **Pro tier** and above
- Requires Chromium, Chrome, or Edge installed on the machine

### Who should update

- Anyone on **6.33.x** who wants agents to generate PDF deliverables in the workspace
- Pairs with the tool surface registry from 6.33.0 — search for `document_render_pdf` if it is not in the hot tool set

## 6.33.0 (2026-06-22)

### Tool surface registry — smarter tool selection for large catalogs

Forge can send a **curated hot set** (~49 common tools) directly to the model and expose the rest via **tool_search → invoke_tool**, staying under provider tool caps (e.g. Grok 200). **Enabled in shipped Forge builds** from this release; local release builds without the CI compile flag stay off until you opt in.

- First-turn system prompt matches the inline tool list (hot tools documented in full; cold tools listed as searchable names)
- Discovery instructions guide the agent to search before assuming a tool is unavailable
- Voice sub-sessions keep the legacy full tool surface
- Disable at runtime with `FORGE_TOOL_SURFACE_REGISTRY=0` if you need the legacy full inline surface

**Known limitation:** MCP tools from a server connected _after_ the session started require a **new session** to appear in the catalog.

### My Issues — clearer Service Desk vocabulary, manual intake, agent tools, and session context

- Promoted Service Desk jobs label the J1 section **Issue Summary** (not Quick Plan)
- My Issues list and detail show **tags** and intake kind (Defect, Improvement, etc.)
- Daily Flow and My Issues tabs no longer show **+ New Project** in the toolbar
- **+ New Issue** on the My Issues tab submits a ticket to Portal Service Desk for team triage — track it under **Submitted by me** (staff) or **My Requests** (all users)
- The agent can list assigned and submitted issues, check status, add comments, resolve tickets, and create new issues
- **Selecting an issue** now updates session context like projects and jobs: an amber **Issue** pill in the session bar, chat resumes per issue when you switch rows, and clearing context returns you to the My Issues tab

### Who should update

- Anyone on **6.32.x** using **My Issues**, **Service Desk promoted jobs**, or **Grok/OpenAI** with the full tool catalog
- Recommended if you hit provider tool-cap errors or want the agent to work issues with proper session context when switching between tickets

## 6.32.1 (2026-06-18)

### Daily Flow — dependency removals that stay removed

Removing a task dependency now sticks. Previously, navigating away (or restarting Forge) could bring the chip back — especially on carried plan tasks after overnight roll. Removals are recorded on the day and honoured across navigation, list refresh, and startup carry.

- **Add and remove dependencies** from the task menu — blocked-by chips show on the task list with satisfied/blocked indicators.
- **Standing briefing gates** respect your choice — if you remove the email → briefing-doc dependency, it will not be re-seeded when you return to the day.
- **Smarter overnight carry** — completed tasks no longer roll forward; tasks you explicitly drop stay dropped; standing process tasks are not duplicated on carry.

### Agent Observatory — rows that hydrate correctly

- **Task numbers and titles** populate on Observatory rows as soon as Daily Flow tasks load — no more anonymous delegated lanes after navigation.
- **Session-scoped rows** — switching context no longer bleeds events between days or jobs.

### Voice — natural speed control

- **Pitch-preserving speed** (WSOLA) — Clara and cast speech stay natural at faster or slower playback, not chipmunk/slurred.
- **Coarser speed slider** — easier to land on a comfortable listening pace.

### Who should update

- Anyone on **6.32.0** who uses **Daily Flow task dependencies**, **Agent Observatory**, or **voice playback speed**.
- Strongly recommended if you removed a dependency and saw it reappear after leaving the day or restarting Forge.

## 6.32.0 (2026-06-13)

### Agent Observatory — finally, a window into what your agents are doing

Delegated tasks and direct persona conversations no longer fight for space in the main Agent Stream. **Agent Observatory** (right rail) gives each agent its own lane.

- **One row per agent** — delegated tasks show as **Task N · title**; direct chats show as **Direct · Patrick** (or Aurora, Lens, etc.). Expand a row to read that agent's stream: your messages, replies, tool calls, and live thinking — without cluttering Clara's conversation.
- **Talk to personas with `@`** — type `@patrick`, `@aurora`, `@lens`, `@architect`, and more in the compose box. Resolved mentions highlight in cyan so you always know who you're addressing. No more mystery routing.
- **STREAM badges** above compose filter what appears in the main Agent Stream. Observatory holds the delegated work — clean separation, no duplicate persona banners.
- **Follow up** on any Observatory row to continue that thread in compose. The faint **cyan row highlight** shows which persona is currently active.
- **All / Direct** toggle — focus on direct persona threads when you want to, or see every tracked lane.
- **Clara knows the Observatory** — ask her how to watch Patrick classify your inbox or follow up with Lens; she can coach you through it.

### Daily Flow polish

- **Skip Plan** during planning when you want to move on without drafting a Quick Plan first.

### Who should update

- Anyone on **6.31.0** or later who delegates Daily Flow tasks or uses **`@persona`** direct messages.
- Recommended after one Observatory UAT pass — expand rows, send `@` messages to two personas, confirm each row only shows its own **You** messages.

> **Note:** Daily Flow task dependencies, inbox cleanup, and process templates shipped in **6.31.0** (12 Jun 2026). This release is **Observatory-only** on top of that baseline.

## 6.31.0 (2026-06-12)

### Daily Flow — task order that actually means something

- **Link tasks on your day** — mark what must finish before something else can start. Blocked tasks show clearly; satisfied dependencies unlock automatically.
- **Jobs can gate your day** — a task can wait until a FORGE job completes, so cross-repo work and daily tasks stay in sync.
- **Add standing processes from the task picker** — morning briefing, inbox cleanup, and other process templates are one click away when you add a task.

### Inbox cleanup — Patrick classifies the whole inbox, you approve once

This is the big one. Blue-moon inbox cleanup is now a **plan → review → confirm** flow instead of a chat roulette.

- **Delegate “Full email clean up”** — FORGE fetches every message in your Gmail inbox (`in:inbox`, not just the Primary tab count) and Patrick classifies each one in **audited batches** you can watch in Agent Stream (`patrick-prep` sessions).
- **Live progress** — while Patrick works, Daily Flow shows how many emails were found and batch progress (e.g. `2/3`), not an endless spinner.
- **Review before anything moves** — Trash, Archive, and **Keep** counts are all inspectable. Click a subject to **read the full email** in-app; pull individual messages out of a batch before you approve.
- **Two confirmations after approve** — only Trash and Archive need Gmail bulk confirm (Keep stays in inbox). When you confirm the last batch, the task completes automatically.
- **No more 48-iteration Patrick loops** on delegate — preparation runs as a server pipeline, not a text agent told to “do nothing.”

### Gmail reliability

- Large inbox surveys and bulk-action previews **finish in seconds**, not minutes — concurrent metadata fetch and sensible timeouts.
- **Drafts include your Gmail send-as signature** (HTML) when you create them from FORGE.

### Who should update

- Anyone using **Daily Flow task dependencies**, **process tasks** (especially **inbox cleanup**), or **Gmail bulk approve** workflows.
- Recommended after a heavy inbox-cleanup UAT pass — this release is the polished pipeline Simon validated on 2026-06-12.

## 6.30.0 (2026-06-10)

### Daily Flow — close your day properly

- **Evening wrap-up ceremony** mirrors the morning briefing: Aurora writes the wrap document, Clara walks you through it section by section, then you **Close day** when you're done.
- **No more typing a wrap-up summary** — the wrap document is the record. Clara won't ask you to repeat what Aurora already wrote.
- **Close day** button replaces "Advance Phase" while you're in Wrapping — enabled once the wrap document is ready.
- **Day notes** — optional scratch pad on the day view for quick reminders (separate from the wrap-up).
- **Reopen today's day** if you wrapped up early and more work appears — same calendar day only.
- **Local Weather** is on by default for morning briefings and wrap-up outlook; turn it off in briefing interests if you prefer.

### Gmail — trash and approvals actually work

- **Trash and untrash** in Needs Attention now use the correct Gmail API path — fixes messages that silently failed or returned errors.
- When trash fails for specific messages, you see **which ones** failed instead of a false "all done".
- **Clara and text agents know when you approve or reject** a draft email or bulk action — no more re-asking after you've already decided in the UI.

### Editor

- Markdown and other previewable files open in **preview** first so you read documents without staring at raw source.

### Who should update

- Anyone using **Daily Flow** (especially voice wrap-up), **Gmail Needs Attention**, or the **in-app editor** for day documents.

## 6.29.2 (2026-06-10)

### Bug reports go to Service Desk

- When an agent files a bug with **Create bug report**, it is sent to the **Portal Service Desk** so you get a real issue key and can triage it in the inbox.
- Bug reports now require **severity** and **tags** so issues are easier to filter and prioritize on the Service Desk.

### Who should update

- Anyone using **agent bug reports** or **Service Desk intake** from Forge.

## 6.29.1 (2026-06-10)

**Critical fix: FORGE failed to open at all after updating from 6.27 to 6.28/6.29. Also fixes the Jobs tab showing no jobs.**

### App would not start after updating

- If you updated from **6.27.x** to 6.28.0 or 6.29.0, FORGE could **fail to launch entirely** — no window, no error. An internal database upgrade step tried to apply a change your database already had, and the app stopped before opening.
- 6.29.1 makes the upgrade system self-healing: it recognises what your database already has, applies only what is missing, and starts normally. **No data was lost** — your days, jobs, and projects are intact.
- Because the broken version cannot open to auto-update, affected users need to **download and install 6.29.1 manually** from the releases page (one time only).

### Jobs are back

- A related issue made the **Jobs tab show 0 jobs** on some databases even though all jobs were safe. The same self-healing upgrade restores them on next launch.

### Who should update

- **Everyone on 6.28.0 or 6.29.0**, and especially anyone whose FORGE **won't open** after updating — install 6.29.1 manually and launch.

## 6.29.0 (2026-06-09)

**Daily Flow completes the morning briefing — Patrick and Aurora work in the background while Clara walks you through the day, without cutting you off mid-sentence.**

### Morning briefing pipeline

- **Patrick** triages your inbox automatically when you open today's day.
- **Aurora** drafts your briefing document from your interests and news sources.
- **Clara** delivers the briefing section by section and discusses it with you **before** planning starts — briefing and planning are clearly separate steps.

### Briefing quality

- Briefing documents use clear sections per topic, with **links to sources** and one story per bullet.
- When you approve your plan, Clara knows the plan is locked — she won't ask again.
- Planning avoids duplicating tasks already on your day.

### Voice reliability

- Clara **waits until you finish speaking** before relaying briefing updates from Patrick or Aurora.

### Daily Flow stage gates

- Formal **stage artifacts** for briefing and wrap-up phases, with visible gate controls on the day view.
- **Plan tracking** improvements including dependencies and overnight task rollover.

### For SCAINET developers (dev builds)

- **Clear Day (dev)** resets today's day for UAT — admin-only, development builds only.

### Who should update

- Anyone using **Daily Flow on voice** for morning briefings or **delegated persona work** (Patrick, Aurora).

## 6.28.0 (2026-06-09)

**Promote Service Desk issues straight into coding jobs — with a repo worktree and Quick Plan ready to review.**

### My Issues → Service Desk job

- **Promote** an assigned issue from **My Issues** to a **Service Desk coding job** in one step.
- Forge **infers the target repository** from linked events, projects, and stack traces — or lets you pick from your tenant’s repo list.
- A **git worktree** is provisioned automatically so the agent can work in the right codebase.
- The job opens at **Plan (J1)** with a **Quick Plan draft** seeded from the issue — review it, add numbered tasks, then approve when ready.

### My Issues polish

- **Selection highlight** in the issue list now shows clearly which ticket you’re viewing.

## 6.27.1 (2026-06-08)

- deps(npm): bump the production-deps group across 1 directory with 9 updates

_Auto-generated — curate before external comms._

> Engineering detail belongs in `docs/CHANGELOG.md`.

## 6.27.0 (2026-06-08)

**Daily Flow planning works the way you intended, voice stays responsive while Patrick works, and Work opens where you actually start your day.**

### Quick Plan ceremony

- **Clara drafts the Quick Plan in voice** (`save plan`) — not ad-hoc “add task” shortcuts during planning.
- **Lock for Approval** in the Quick Plan panel (or Clara’s submit) stages the plan without creating tasks.
- **Approve Plan** (UI only) turns each line into a task and moves the day to **Executing**.
- **Skip planning anytime** — advance phase without a plan if you want to rush through; add tasks later.
- **Quick Plan** is now collapsible and **tucks away automatically** when you enter Executing so task work stays front and centre.
- Planning guidance **refreshes when the day changes phase** so Clara’s instructions stay current.

### Briefing & cast personas

- **Structured briefing ceremony** for Daily Flow — email triage (Patrick), calendar snapshot, task rollover, and a clear path into Planning.
- **Cast personas** (Patrick, Lens, Quill, …) load their tool policies correctly without backend warnings.
- **Delegated briefing** uses cast-specific instructions without cluttering the main agent identity.

### Voice reliability during delegation

- **Voice tools no longer freeze** for the full duration of a delegated briefing or inbox review while a text agent runs in the background.

### Email-linked tasks

- **Create tasks from Needs Attention emails** via voice with the same source linkage as the UI.
- **Needs attention** starts **collapsed** so your task board is the focus until you expand intake.

### Work tab

- **Daily Flow** is now the **first tab** and opens **by default** — Jobs in the middle, Projects on the right.
- **Super admins and admins:** filter projects by **My projects** or **All tenancy** (Work tab and project picker). Defaults to **My projects**.

### Who should update

- Anyone running **Daily Flow** on voice (planning → lock → approve) or **delegated briefing**.
- **Tenant admins** who want a focused project list without losing tenancy-wide visibility.

## 6.26.0 (2026-06-08)

**My Issues — work assigned tickets inside Forge, without leaving your desk.**

### My Issues (SCAINET staff)

- New **My Issues** tab in Work Hub shows incident tickets **assigned to you** from Portal Service Desk.
- Read linked error events, add comments, **resolve** tickets, or **promote** to a local Job with a quick plan and starter tasks.
- Real-time inbox updates when triagers assign work on Portal.

### Smarter error priority

- New Forge-captured errors get an automatic **severity** rating so triage queues are easier to prioritise.

### Work Hub polish

- Clearer tab icons; My Issues uses distinct inbox styling so it is easy to spot.

## 6.25.0 (2026-06-05)

**Google Workspace goes deep inside Daily Flow — read mail, manage calendar, and let Patrick clean your inbox with your approval.**

### Email in FORGE

- **Click any Needs Attention email** to read the full message (and load the whole thread) without leaving FORGE.
- **Filter intake** by Today, All Unread, Drafts, and more; section expands and collapses so it does not dominate the day view.
- **Draft replies** go through an approval queue — agents draft, you approve and send.
- **Patrick** is your email specialist: delegated email tasks route to him; he can search, label, archive, filter, and stage bulk cleanups for your confirmation.

### Calendar in FORGE

- **Tap a calendar item** to open an in-app event sheet — view details, edit, **reschedule** (if you created the event), and **RSVP**.
- Create tasks from events with suggested titles and email/event details pre-filled.

### Safer inbox cleanup

- **Bulk trash, archive, and label** actions from Patrick are staged for your review — trash always needs a confirm; large batches do too.
- **View the list** of emails in a staged batch and remove any you want to keep before approving.

### Audit and transparency

- Human approvals (send, trash, bulk confirm) and persona handoffs are now recorded in the audit trail.
- Tool calls and results show in the Agent Stream by default so you can see what agents did.

### Who should update

- Anyone using **Google Workspace** in Settings and **Daily Flow** who wants to stay in FORGE for mail and calendar instead of switching to the browser.

## 6.24.2 (2026-06-04)

**Smarter task delegation and more reliable Job / Daily Flow views while the agent is working.**

### Task delegation

- When you delegate a task to a worker agent, that worker **stays focused on the assigned task** — it can no longer re-delegate, jump to other jobs, or mark the wrong task complete.
- **Delegate all remaining** and single-task delegation both produce cleaner worker sessions that finish with the right completion step.

### Job and Daily Flow UI

- **Job and Daily Flow detail screens stay in sync** when the agent navigates or updates tasks, plans, or board items during a session — no more stale panels after the agent moves on.
- **Navigation is more consistent** whether you use voice commands or let the agent drive the UI.

### Who should update

- Anyone using **Jobs**, **Daily Flow**, or **task delegation** who saw wrong screens, stale task lists, or workers that tried to orchestrate instead of execute.

## 6.24.1 (2026-06-02)

**Stability Improvements**

- Fixed an issue where the app could fail to check for updates with an internal error
- Improved reliability of AI provider connections during temporary network issues
- Fixed a startup delay that could occur when checking for updates
- Update notifications now link to public release notes for easier access

**Under the Hood**

- Various internal improvements to error handling and resilience
- Updated testing infrastructure

## 6.24.0 (2026-05-28)

**Connect Google Workspace and bring calendar and email into Daily Flow.**

### Google Workspace in Settings

- **Connect Gmail and Google Calendar** from Settings → Integrations using one Google sign-in (OAuth).
- **Built-in setup guide** in the credentials panel walks you through creating Google Cloud OAuth credentials and pasting Client ID / Secret.

### Daily Flow

- **Calendar intake** shows upcoming events from your primary Google Calendar for the day you are planning.
- **Email intake** surfaces recent Gmail messages relevant to your flow.
- **Add as task** from a calendar event or email thread to drop it onto your board without retyping.

### Who should update

- Anyone using **Daily Flow** who wants calendar and email context in one place.
- Requires a Google account and OAuth app credentials (free tier; guide in-app).

### Notes

- This release does **not** include the in-app updater toast fix; that ships separately in the next patch.

## 6.23.1 (2026-06-02)

**Fixes a startup hang that could leave the app stuck on “Initializing…” after installing a release.**

### Startup reliability

- **Splash screen no longer blocks** while checking for updates — the app reaches the sign-in screen within a few seconds even on slow or offline networks.
- **More resilient startup** when loading saved API keys and connecting background services.
- **Settings no longer shows empty providers** after upgrade when keys exist in the environment — model discovery keeps working instead of reporting zero models.
- **Saving in Settings is faster and safer** — saving never wipes a working key, a momentary network hiccup no longer clears your discovered models, and discovery can’t hang the dialog.

### Who should update

- **Anyone on 6.19.4 or later** who saw the app freeze on the loading splash after install, or who stayed on 6.19.3 to avoid the issue.
- Recommended for all users on the stable or beta update channel.

## 6.23.0 (2026-06-02)

**Drag files in the explorer, manage them like VS Code, and open a terminal where you’re working.**

### File explorer

- **Drag and drop** files and folders within your workspace — drop onto a folder or empty space to move items to that location, with clear highlights for valid targets.
- **Right-click empty space** in the explorer to create a new file or folder at the workspace root (not only on existing rows).
- **Richer context menu:** copy, cut, paste, duplicate, reveal in Finder (or your platform’s file manager), copy name/path, and **Open in Terminal**.
- **Multi-select** with Shift or ⌘/Ctrl-click for bulk copy, cut, paste, and delete.
- **Inline rename** — press F2 or use Rename from the menu (no popup dialog).
- **Import from Finder** — drag files from macOS Finder into a folder or the explorer background to add them to your workspace.
- When you move or rename a file that’s open in the editor, your tab path updates; unsaved changes are protected with a confirmation before the move.

### Terminal

- **Open in Terminal** from the explorer opens a shell in the right folder and shows the terminal panel if it was hidden.
- Terminal tabs are more reliable when switching workspaces or opening shells from the explorer — fewer blank or stuck terminal panels.

### Who should update

- Anyone who reorganises files in the explorer or uses **Open in Terminal** from the file tree.

## 6.22.1 (2026-06-01)

**Fixes a launch hang where FORGE could stay on “Initializing…” and never reach sign-in.**

### Startup reliability

- FORGE no longer waits for an online update check before showing the sign-in screen. Update checks still run in the background after launch.
- If moving API keys into the secure vault takes longer than usual (first launch after an update), the app continues starting instead of waiting indefinitely.

### Who should update

- Anyone on **6.22.0** who sees the splash screen freeze at **Initializing…** should install **6.22.1**.

## 6.22.0 (2026-06-01)

**See how FORGE builds your agent prompts — and switch views without waiting.**

### Prompt Library (SCAINET team)

If you sign in with a SCAINET tenant account, open **Settings → Prompt Library** to:

- Browse the catalog of prompt injection points and dictionaries.
- Preview the **effective prompt stack** for your current session (project, job, daily flow, voice, or persona).
- Pick a persona and see which profile blocks apply before you start a session.
- In **development builds**, edit persona profile text and reload from disk to iterate quickly (shipped apps still use the embedded profiles until hot-reload ships).

### Voice & session context

- **Live session context** during voice now reflects **voice** prompts, not the text agent defaults — so previews and persona behaviour match what you hear in realtime voice mode.

### Smoother navigation

- Opening **Explore**, a **job**, or a **daily flow** day switches the main view immediately while workspace and agent setup finish in the background — less “stuck on the hub” feeling on slower machines.

## 6.21.2 (2026-06-01)

**The agent tool system is now fully modular — faster to extend and more reliable under the hood.**

### Agent tools

- The remaining built-in agent tools now run through the modular registry (**169 tools** total), including Board of Directors governance, marketplace search and install, Gmail integration, PDF reading, and environment helpers.
- Tool routing and validation behave the same from your perspective; this release is primarily an architecture and reliability improvement for future agent capabilities.

### Behind the scenes

- CI runs faster on merges to the main branch by skipping duplicate full test suites when changes were already validated on the pull request.

## 6.21.1 (2026-06-01)

**Explore mode now has a persistent workspace, and navigation back from detail views feels correct.**

### Explore workspace

- Explore uses a dedicated sandbox folder under your Forge data directory instead of a throwaway temp path.
- In **Settings → Explore workspace**, you can choose a custom folder or reset to the Forge default.
- The file explorer and agent working directory stay in sync with your Explore sandbox.

### Better navigation when leaving detail views

- When you open a project, job, or daily flow detail and then go back, FORGE restores the workspace you had before — including Explore mode — instead of leaving the explorer pointed at the wrong folder.

### Behind the scenes

- CI runs faster on routine merges by skipping redundant full test suites while keeping PR checks as the quality gate.
- Automated version bumps now go through a pull request so they are tested like any other change.

## 6.21.0 (2026-05-30)

**More agent tools migrated and clearer error handling.**

### Agent tools (Wave 10)

Fifteen additional agent tools now run through the modular tool registry (140 tools total), including:

- **Code intelligence** — extract symbols, map dependencies, analyse complexity, and inspect scope at a line in source files.
- **HTTP requests** — agents can call external APIs directly when needed.
- **GitHub project linking** — connect a lifecycle project to a GitHub repository.
- **Reference documents** — list and read project reference docs from the workspace.
- **Portal tasks** — create and list tasks on the SCAINET Platform from within FORGE.
- **Bug reports** — submit structured bug reports to Nexus with optional screenshots and W5 checkpoint links.
- **Morpheus integration** — import ideas, run auto S0 intake, notify thinkers, and track revenue events.

### Reliability improvements

- Creating a Portal task or submitting a bug report now fails clearly when the upstream service rejects the request, instead of appearing to succeed.
- Bug reports with a missing or blank description are rejected immediately instead of being sent to the server.
- Morpheus notification tools surface database lookup failures instead of failing silently.
- Opening a project no longer fails when lifecycle stage personas need to be synced — duplicate persona name conflicts are reconciled automatically.
- When you ask an agent to delegate a job task, it will retry if it tries to finish without actually calling the delegation tool.
- Constitution Guard blocks on sensitive operations now appear in the audit trail instead of being silently skipped.
- Delegating a job task accepts simpler task references (sequence numbers like `2` or shorthand like `TASK-002`), not only full canonical ids.

## 6.20.0 (2026-05-30)

**Smarter detail views and a complete tool registry migration.**

### Detail views stay up to date

When an agent updates a job, daily flow, or project while you have the detail screen open, the UI now refreshes automatically — task lists, stage rails, and plan content update without navigating away and back. Refreshes are debounced and coalesced so rapid changes do not cause flicker or redundant network calls. Returning to the app after switching windows triggers a stale-data check on open detail views.

### Agent tools (Wave 9)

Twenty-two additional agent tools now run through the modular tool registry (125 tools total), including:

- **W5 cognitive checkpoints** — record and present decisions, generate handovers, and manage context snapshots.
- **Version-control conflict resolution** — show, resolve, abort, and undo merge conflicts; regenerate lockfiles when needed. Tool failures now surface clearly to the agent instead of appearing as successful runs with hidden errors.
- **CATALYST profiles and gates** — set cognitive profiles, run multi-pass refinement, and check or release lifecycle gates.
- **Services integration** — create Portal projects from jobs, present artefacts, track milestones, capture feedback, and back-propagate updates.

### Reliability improvements

- Optimistic UI updates for task changes reconcile correctly when background refreshes complete.
- Audit-driven refresh fallbacks no longer duplicate work already handled by domain events.
- CI guards help prevent regressions that would bypass the new refresh coordinator.

## 6.19.4 (2026-05-29)

- **Stable and Beta update channels** — In Settings → Updates, choose **Stable** (recommended for everyday use) or **Beta** (pre-release builds that may be less stable).
- **Clearer release notes** — Update notifications now link to plain-language release notes instead of the internal engineering changelog.
- **Beta indicator** — The **Beta** badge in the title bar appears only when you have opted into Beta updates; it disappears when you switch back to Stable.
- **Existing installs** — If you have been using FORGE before this release, you remain on the Beta update channel until you choose Stable in Settings → Updates.

## 6.15.4 (2026-05-27)

- Agent briefings are scoped to the assigned task so responses stay focused on what you asked for.

## 6.15.3 (2026-05-26)

- **Faster voice connect** — Starting voice in a project or daily flow no longer stalls while the app loads history.
- **Smoother app updates** — Event handling is consolidated so shell notifications and file-change updates behave more reliably.
- **Jobs visible again** — Work Hub lists jobs created before recent account changes, so nothing appears missing after an update.
- **Voice session timeout** — Voice connect no longer hangs indefinitely if the realtime service is slow to respond.
