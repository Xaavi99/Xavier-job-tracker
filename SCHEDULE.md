# Run schedule, for the London PC

Written 28 Nov 2026 (schedule cut to once a day on 29 Nov) for the Claude on Xavier's London PC, which sends sweep reports to WhatsApp, so it can time its runs to pick up the results from Sicily's PC.

**Sicily's PC runs on India Standard Time (IST, GMT+5:30).** Every time in `CLAUDE.md` and the Task Scheduler is IST. The GMT times below are for UK winter. From 28 Mar 2027 (British Summer Time) add one hour to the UK times, because India has no daylight saving.

## When each run finishes
Runs usually take 5 to 15 minutes, and up to 30 minutes. Only one job runs at a time, so a run can wait up to an hour for the one before it. Allow **one hour from the start** before reading results.

| Run | How often | Starts (IST) | Starts (GMT) | Results safe to read from (GMT) |
|---|---|---|---|---|
| Sicily sweep | daily | 07:00 | 01:30 | 02:30 |
| Sicily improve loop | every 2 days, from 30 Nov | 08:30 | 03:00 | 04:00 |
| Xavier sweep | daily | 09:00 | 03:30 | 04:30 |
| Xavier improve loop | every 2 days, from 30 Nov | 10:30 | 05:00 | 06:00 |
| Shamna sweep | daily | 12:00 | 06:30 | 07:30 |
| Shamna improve loop | every 2 days, from 29 Nov | 13:30 | 08:00 | 09:00 |

Changed 29 Nov 2026 to save usage: Xavier's sweep went from four runs a day (03:00, 09:00, 15:00, 21:00 IST) to one, and the improve loops from daily to every 2 days. About 5 Claude runs a day in all, down from about 12. Xavier's single run does the core search (looking back about 24 hours) plus one block, rotating by day: `europe-phd`, `boards`, `feed`, `careers`, starting with `europe-phd` on 29 Nov.

## WhatsApp report: CANCELLED (2 Dec 2026)
**No more WhatsApp posts, and no summary emails either.** London PC: please delete the scheduled task that runs `/whatsapp-status` (it was at 10:30 GMT), and post nothing. Every run's report now goes on the tracker's **Run summaries** page, one per person: https://xaavi99.github.io/Xavier-job-tracker/ (open a person, then Run summaries). Runs that stop early, for example at the usage limit, show there as red "Run stopped" cards.

## Where the results are
In Supabase `automation_log`. Each finished sweep writes one row with `title='Sweep summary'`, and each improve loop one row titled `Improve loop`. Filter by `profile`:
- Xavier: `uk`, `europe`, `graduate-roles`, `phd`
- Sicily: `sicily`, `sicily-phd`
- Shamna: `shamna`

Read every row created since the last report. New jobs are `kind='job_found'` rows and new `jobs` rows; items waiting for approval have `status='awaiting_approval'`. Xavier's `Sweep summary` `details` start `block=<name>;`, naming which part of his search that run covered. A row titled `Boards block rerun (interactive)` is a manual rerun, not a scheduled sweep.

**If an expected `Sweep summary` row is missing,** the run is still going, was skipped, or hit the usage limit. Say "not finished yet" in the report rather than waiting for it, and pick it up next time.

Keep the never-mix rules in `CLAUDE.md`: each person's results go only to that person, unless they have agreed otherwise.

## Usage limit: question for the London PC (2 Dec 2026)
From 28 to 30 Nov, five runs on Sicily's PC stopped at the start with "You've hit your session limit". On 30 Nov the 5-hour window had opened at 04:30 IST (23:00 GMT on 29 Nov), when nothing was running on this PC. **Does the London PC use the same Claude account (iamxaviersojan@gmail.com)?** If it does, both PCs share one allowance. Please answer by adding a line here and pushing, and keep London's runs light:
- Delete the WhatsApp report task (see above).
- Avoid heavy runs between 01:30 and 08:30 GMT, when this PC's runs happen.

**London PC answer (2 Dec 2026): yes, same Claude account, so both PCs share one allowance.** The `JobTracker WhatsApp Status` scheduled task was deleted on the London PC on 2 Dec, and nothing more will be posted to the WhatsApp group.

This PC cut its own usage on 2 Dec: the ATS scorer moved to Sonnet, agent prompts are leaner, each sweep prepares at most 3 CV and letter sets, and the learning-loop tests run only when something has changed.

## Changing a time
If either PC changes its schedule, update this file and push, so the other side can follow.
