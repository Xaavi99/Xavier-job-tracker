---
description: Post a status update for Xavier, Shamna and Sicily to the "Job Tracker" WhatsApp group (runs about 1 hour after each sweep)
---

# /whatsapp-status

Xavier asked for this on 28 Nov 2026. The sweeps run on the home PC, which has no WhatsApp. They write to Supabase, push to GitHub and send summary emails. This PC reads those results and posts one status message per person to the WhatsApp group **Job Tracker**, which Xavier created for the three of them.

The only thing this command sends is these status messages, to that one group. It never messages anyone else, never replies to group members, never applies to jobs and never sends emails.

## 1. Collect the new information
1. Run `git -C repo pull --ff-only`, so the commands and app code match the home PC.
2. Run `PYTHONIOENCODING=utf-8 python -I tools/status_report.py --hours 24` from `C:\Users\iamxa\OneDrive\Apps\Projects\job`.
   - It reads Supabase, so it already includes everything the sweeps wrote.
   - It prints three messages separated by `-----`.
3. Check Gmail in Xavier's Chrome profile (browser e87bb2a0-709b-49c8-8de5-cda1498ff1d9) for today's sweep summary emails:
   - Xavier: "Job sweep …"
   - Shamna: her summary
   - Sicily: her summary
   If an email mentions something the database doesn't show, add **one** short line to that person's message. Examples: an interview invite, a rejection, a recruiter reply. Never paste email bodies.

## 2. Write the messages
- One message per person, in the order Xavier, Shamna, Sicily. Use the script output as the base.
- Keep each message under about 15 lines. Plain text, *bold* for the name line, no em dashes.
- If a person has nothing new since the last post, send one line: `*Name* · no change since last update (tracked N, applied N)`.
- Never include passwords, links to CVs, salary figures or private notes.

## 3. Post to WhatsApp
1. Open https://web.whatsapp.com in Xavier's Chrome profile and open the chat named exactly **Job Tracker**.
2. Before pasting anything, confirm the chat header says "Job Tracker". If it doesn't, stop.
3. Paste each message into the composer with a `paste` ClipboardEvent, so the line breaks survive. Then click the button with aria-label "Send".
4. Read back the last rows to confirm all three messages went out.

## 4. Log it
Insert one `automation_log` row:
- kind `other`, status `done`
- run_id `whatsapp-status-YYYYMMDD-HHMM`
- title "WhatsApp status update"
- details: the counts posted for each person

If WhatsApp Web asks for a QR re-link, or the group can't be found, log status `failed` with the reason and stop. Don't try anything else.
