---
description: Post a status update for Xavier, Shamna and Sicily to the "Job Tracker" WhatsApp group (London PC, once a day at 10:30 UK time)
---

# /whatsapp-status

Xavier asked for this on 28 Nov 2026. The sweeps run on Sicily's PC (IST), which has no WhatsApp. They write to Supabase and push to GitHub. This London PC turns those results into one message per person and posts them to the WhatsApp group **Job Tracker**, which Xavier created for the three of them.

Xavier set up this group as the shared place for all three reports. That makes the group the agreed exception to the CLAUDE.md "never mix" rule about where results go. Everything else in that rule still applies.

**Run time:** once a day at 10:30 UK time (three a day until 29 Nov 2026, when the home PC cut its sweeps to about 5 runs a day). SCHEDULE.md explains why. In British Summer Time, keep the same UK clock times only if SCHEDULE.md says so.

The only thing this command sends is these messages, to that one group. It never messages anyone else, never replies to members, never applies and never emails.

## 1. Collect
1. Run `git -C repo pull --ff-only origin main` (the home PC pushes to `main`; a plain pull follows the checked-out branch and misses it). Then read `repo/SCHEDULE.md` in case the times or sources changed.
2. From `C:\Users\iamxa\OneDrive\Apps\Projects\job`, run `python -I tools/status_report.py`. It prints three messages separated by `-----`. It already covers:
   - everything since the last post (new jobs judged by id)
   - whether a `Sweep summary` row arrived
   - interviews, hot jobs, deadlines and approvals waiting
3. Don't read anyone's Gmail for this. The database is the source.

## 2. Messages
- Send the script output as it is, one message per person, in the order Xavier, Shamna, Sicily.
- If a person's message says 0 new roles, 0 applied and "no new sweep yet", shorten it to: `*Name* · no change since last update (tracked N, applied N)`.
- No em dashes. Never include passwords, CV links, salary figures or private notes.

## 3. Post
1. Open https://web.whatsapp.com in Xavier's Chrome (browser e87bb2a0-709b-49c8-8de5-cda1498ff1d9). Open the chat named exactly **Job Tracker**.
2. Check the header reads "Job Tracker". If it doesn't, stop.
3. For each message, paste it into `#main footer div[contenteditable="true"]` with a `paste` ClipboardEvent, so the line breaks survive. Then click `#main footer button[aria-label="Send"]`.
4. Read back the last rows to confirm all three went out.

## 4. Log
After a successful send, run `python -I tools/status_report.py --log`. It reprints the messages and writes the `automation_log` row, including `maxjob=`, which the next run uses as its starting point.

**If WhatsApp Web needs a QR re-link or the group is missing:**
- Don't run `--log`, so the next run still covers this period.
- Write a `failed` row with the reason, then stop.
