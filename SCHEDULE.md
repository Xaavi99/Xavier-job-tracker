# Run schedule, for the London PC

Written 28 Nov 2026 for the Claude on Xavier's London PC, which sends sweep reports to WhatsApp, so it can time its runs to pick up the results from Sicily's PC.

**Sicily's PC runs on India Standard Time (IST, GMT+5:30).** Every time in `CLAUDE.md` and the Task Scheduler is IST. The GMT times below are for UK winter. From 28 Mar 2027 (British Summer Time) add one hour to the UK times, because India has no daylight saving.

## When each run finishes
Runs usually take 5 to 15 minutes, and up to 30 minutes. Only one job runs at a time, so a run can wait up to an hour for the one before it. Allow **one hour from the start** before reading results.

| Run | Starts (IST) | Starts (GMT) | Results safe to read from (GMT) |
|---|---|---|---|
| Xavier sweep | 03:00 | 21:30 (day before) | 22:30 |
| Sicily sweep | 07:00 | 01:30 | 02:30 |
| Sicily improve loop | 08:30 | 03:00 | 04:00 |
| Xavier sweep | 09:00 | 03:30 | 04:30 |
| Xavier improve loop | 10:30 | 05:00 | 06:00 |
| Shamna sweep | 12:00 | 06:30 | 07:30 |
| Shamna improve loop | 13:30 | 08:00 | 09:00 |
| Xavier sweep | 15:00 | 09:30 | 10:30 |
| Xavier sweep | 21:00 | 15:30 | 16:30 |

## Recommended WhatsApp report times (GMT)
- **10:30: the main daily report.** By then all three people's sweeps and improve loops for the day are done, including Xavier's 03:30 and 09:30 sweeps.
- **16:30:** Xavier's 15:30 sweep.
- **22:30:** Xavier's 21:30 sweep (logged as the next day's 03:00 IST run).

If only one report a day is wanted, send it at 10:30 GMT.

For `/whatsapp-status` ("about 1 hour after each sweep"), schedule it at **10:30, 16:30 and 22:30 GMT**. These three cover all nine runs, and none of them catches a run halfway through. Use a window that reaches back to the previous post rather than a fixed 24 hours, or each update repeats the last one.

## Where the results are
In Supabase `automation_log`. Each finished sweep writes one row with `title='Sweep summary'`, and each improve loop one row titled `Improve loop`. Filter by `profile`:
- Xavier: `uk`, `europe`, `graduate-roles`, `phd`
- Sicily: `sicily`, `sicily-phd`
- Shamna: `shamna`

Read every row created since the last report. New jobs are `kind='job_found'` rows and new `jobs` rows; items waiting for approval have `status='awaiting_approval'`. Xavier's `Sweep summary` `details` start `block=<name>;`, naming which part of his search that run covered. A row titled `Boards block rerun (interactive)` is a manual rerun, not a scheduled sweep.

**If an expected `Sweep summary` row is missing,** the run is still going, was skipped, or hit the usage limit. Say "not finished yet" in the report rather than waiting for it, and pick it up next time.

Keep the never-mix rules in `CLAUDE.md`: each person's results go only to that person, unless they have agreed otherwise.

## Changing a time
If either PC changes its schedule, update this file and push, so the other side can follow.
