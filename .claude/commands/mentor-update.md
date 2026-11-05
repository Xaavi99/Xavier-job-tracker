---
description: Draft Xavier's weekly progress update to his IMarEST mentors (Timothy Hunter and Stuart Scorer) covering jobs applied, rejections, interviews and current status, then queue it for approval. Never sends on its own.
---

# /mentor-update

Xavier has two IMarEST Member-to-Member mentors, both active since Oct 2026 (record in `job/Xavier_Sojan_IMarEST_Mentor_Questions.docx`):
- **Timothy Hunter** (Equipment Authority Manager, Scotland): offshore wind, floating structures, analyst and OPEX modelling roles, ROV and ROC companies. His advice: map out companies on LinkedIn, including InterMoor and ROV providers.
- **Stuart Scorer** (Principal Engineer, North West England, Fellow): says the CV points to reliability. His advice: reliability and uptime roles in oil and gas, chemical manufacturing and nuclear (EDF, Rolls-Royce), using API 581, NDT and IMarEST.

Xavier asked on 31 Oct 2026 to send both of them a progress update **every week**, covering jobs applied, rejections and status. This command prepares those two updates and queues them. Sending only happens in `/send-approved` after Xavier says yes in chat.

## When it runs
- Weekly, on or after **Saturday** (first update sent 31 Oct 2026).
- `/daily-sweep` step 9 checks the last `mentor_update` row. If the latest is 7 or more days old, it runs this command before the summary email and lists the two drafts under "Waiting for your approval".
- Xavier can also run it by hand at any time.

## Steps

### 1. Load last week's snapshot
`GET /automation_log?kind=eq.mentor_update&title=eq.Weekly%20status%20snapshot&order=created_at.desc&limit=1`. Its `payload.jobs` is a map of job id to status from last week. If none exists, treat the window as the last 7 days by `jobs.date`.

### 2. Pull current status
- Jobs for Xavier's profiles only: `profile in (uk, europe, graduate-roles, daniel-may, phd)`. Never include Shamna or Sicily.
- Build these lists by comparing with the snapshot (and `jobs.date` within the window for Applied):
  - **Applied this week:** company, role, date.
  - **New rejections:** company, role.
  - **Interviews:** new and still open, with stage and date if known (Gmail and calendar from the sweep).
  - **Declined by Xavier:** with a one-line reason from `notes`.
  - **Totals to date:** applied, in progress (Applied with no answer), interviews, rejections.
- Target companies (`target_companies`, profile `uk`): status moves this week, for example to_contact to contacted, and new LinkedIn contacts made. Split the moves by mentor: Tim owns rows whose `route_in` starts with `Tim:` plus the offshore wind contractor groups; Stuart owns rows starting `Stuart:`.
- Events and networking: search Gmail for the window (`imarest event OR "Aberdeen Maritime Branch" OR ticket OR webinar`) and LinkedIn acceptances from speakers. Only say "attended" when Xavier confirms it or a ticket and follow-up show it; otherwise say "registered for". First one: the IMarEST Aberdeen Maritime Branch talk on 28 Oct 2026 (Lee Goulding, TWP, Bowdun wind farm concept), where Lee connected on LinkedIn afterwards.
- Learning and registration: progress on Offshore Wind Learning, IMarEST CPD entries, API 580 preparation, driving test (expected Dec 2026) only if Xavier mentions it. Read `job/offshore-wind-courses.md` and ask Xavier for anything not on file. Never invent progress.

### 3. Draft two messages
Use the same facts in both, but put each mentor's area first.
- **Tim:** offshore wind, floating, OPEX and analyst, ROV and ROC applications, and companies mapped or contacted from his list.
- **Stuart:** reliability, integrity and RBI applications in oil and gas, chemical and nuclear, plus registration and CPD progress.

Format (plain text, about 200 to 250 words):
```
Subject: Weekly update <DD Mon YYYY>

Dear <Tim/Stuart>,

Here is my update for the week.

Applied (<n>): <company, role> one per line
Rejections (<n>): <company, role>
Interviews: <company, stage, date> or "none yet"
Status overall: <applied total> applied, <open> awaiting a response, <interviews> interviews, <rejections> rejections.

From your advice: <2 or 3 lines on their focus area: companies contacted, roles found, what I learned>
Next week: <2 or 3 concrete actions>
One question: <one specific question for this mentor, ideally about a rejection or an upcoming interview>

Kind regards,
Xavier
```
Rules: British spelling, first person, no em dash, outcome-first. Don't list more than 8 jobs per section; summarise the rest as "and <n> more". Never mention the IHCL internship. Don't give salary details or recruiter client names unless public.

### 3b. Editable Word update (Xavier, 31 Oct 2026)
Build one Word file per mentor in `job/`, named `Xavier_Sojan_Mentor_Update_<Tim|Stuart>_<DDMonYYYY>.docx`, using the layout of the first one (31 Oct 2026). Sections:
- title and greeting, then what's attached
- 1 Summary at a glance (table)
- 2 Recent applications and the trend (Xavier, 1 Nov 2026): at least 15, normally the 20 most recent dated applications (date, company, role, area, outcome so far), then a table of applications per period with rejections, interviews and areas, and one or two sentences on the trend
- 3 Interviews, online tests and rejections (search Gmail for test and assessment invites such as SHL and the Civil Service Numerical Test, with their deadlines)
- 4 Events
- 5 Progress on your advice
- 6 Plan for next week
- 7 My question for you
- Appendix: every application and its status

Use Calibri and navy headings. Don't use content controls or locked fields, so Xavier can edit it freely. Add the file to the row's `payload.attachments`.

### 4. Queue and snapshot
- Insert two `automation_log` rows: `kind='mentor_update'`, `status='awaiting_approval'`, `recipient` = mentor name, `title='Weekly update <date>: <mentor>'`, `details` = full draft, `payload` = `{"channel": "<see below>", "attachments": []}`.
- Insert one row `kind='mentor_update'`, `status='done'`, `title='Weekly status snapshot'`, `payload.jobs` = `{id: status}` for every job in the profiles above, so next week can diff.

## Delivery: Gmail drafts only (Xavier, 31 Oct 2026)
Xavier reviews and sends these himself. **Never click Send.**
- In Xavier's Chrome (Gmail), compose a new email and fill it in:
  - **To:** read the addresses from `profile/uk/mentors.md` (kept out of this public repo). Tim gets both his addresses together; never use his old Briggs Marine address.
  - **Subject:** `Weekly update, <DD Month YYYY>: <short topic>`.
  - **Body:** a short cover note: what's attached, a one-line summary of the numbers, and the one question.
  - **Attachments:** the Word update, plus a CV or map only when they have changed.
- Check that recipients, subject and attachments are right, then click **Save & close** and confirm the email shows in Drafts.
- Set the row to `approved`, with `payload.channel='gmail_draft'`. Xavier tells you when it's sent, and then the row becomes `sent`.
