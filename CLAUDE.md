# Job tracker for three people

This PC (`C:\Users\sicil`, Sicily's PC) runs the job searches for **Xavier Sojan**, **Sicily Sojan** and **Shamna K**. They are kept completely apart. `people.json` is the source of truth for who owns which folder, database profiles, Chrome profile and Gmail.

The person chatting here is often **Sicily**, not Xavier. Speak to whoever is typing, and never sign anything as Xavier unless he is the one asking.

## Layout
```
xavier/profile/{uk,europe,graduate-roles,phd}/   xavier/applications/<slug>/
sicily/profile/                                  sicily/applications/<slug>/
shamna/profile/                                  shamna/applications/<slug>/
```
The three person folders, `profile/` and `.env.local` are gitignored (personal data). `profile/_template` is the starting point for a new person. `daniel-may/` holds an older, inactive profile for Daniel May (database profile `daniel-may`); no sweep runs for him. Some old Xavier rows point to files on his London PC (`C:/Users/iamxa/...`), which don't exist here. Build scripts live in `C:\Users\sicil\tools` (`build_cv.py`, `build_letter.py --sender <person>`).

## Never mix
1. **Resolve the person first.** For a job, its `profile` column maps to a person through `people.json` `dbProfiles` (`uk`, `europe`, `graduate-roles`, `phd` = Xavier; `sicily`, `sicily-phd` = Sicily; `shamna` = Shamna). For a sweep, the person is in the command name.
2. **Files:** read and write only `<person>/...`. Source facts come only from that person's profile folder (`dbProfiles[profile]`).
3. **Database:** every query and insert is filtered or tagged with that person's own `profile` values. Never write a row with another person's profile.
4. **Documents:** that person's `letterSender` for `build_letter.py --sender`, and their `filePrefix` for file names. Never another person's name, email or phone.
5. **Browser:** only that person's Chrome profile and Gmail (below). Never read or send from another person's account, even when it is signed in to the same Chrome.
6. Run reports go only in that person's own rows (their `profile`), which only their Run summaries page shows.

## Learning from rejections
Each person has `<person>/learnings.md`. `/improve-loop <person>` writes it every day from their own rejection emails and a test application.
- Every sweep reads its **Rules now in force** before screening jobs, and skips or down-tiers roles the rules rule out. Sweeps and tailoring read only the **Rules now in force** and **What we are missing** sections (`sed -n '/^## Rules now in force/,/^## Patterns/p' <person>/learnings.md`). The rejection log and workflow fixes, about two-thirds of the file, are history for `/improve-loop`.
- `/tailor-application` applies the rules to every CV and letter.
- Its **What we are missing** list is a set of questions for the person; never invent the answers.
- **At the start of every interactive session,** check each `<person>/learnings.md` for items marked `**Open, needs applying:**`. Scheduled runs can't edit `.claude/commands/`, so they leave those fixes for you. Tell the user what is waiting, apply each one that is sound, and relabel it `Applied <date>`.

## Browser check (every sweep, every `/send-approved` batch and every `/improve-loop`)
Read the person's `chrome` block in `people.json`.
- **`chrome` is null:** no Gmail, LinkedIn, messages or Easy Apply. Run the public job search only, and say so in the report.
- **Otherwise:**
  1. Call `list_connected_browsers`. If their `deviceId` is listed, `select_browser` it. Don't open a Chrome window: their profile is already running.
  2. If `deviceId` is null or not listed (the id changes when the extension reconnects), try each connected browser in turn with check 3, closing that browser's tab before moving on, and write the id that passes into `people.json`. Only if none passes, run `powershell -File C:/Users/sicil/tools/open-chrome.ps1 -Person <person>` (it opens one blank window in their Chrome profile, or prints `NO CHROME PROFILE`) and try again. Never run it twice in one run.
  3. Call `tabs_context_mcp` with `createIfEmpty: true` and use the **one** tab it gives you for the whole run: Gmail, LinkedIn and searches all navigate in this tab. In it, open `https://mail.google.com/mail/?authuser=<gmail>`. Gmail redirects to `/mail/u/<N>/` for that account, and the page title must contain their `gmail`. Use that `<N>` for every Gmail URL for the rest of the run. Never use a fixed `u/` number: the order changes whenever an account signs in or out (on 23 Nov 2026 Sicily's Chrome swapped to u/0 = Sicily, u/1 = Xavier).
  4. Open `https://www.linkedin.com/in/me/`. It must resolve to `/in/<linkedinSlug>/`. If `linkedinSlug` is null, record the slug it resolves to in `people.json` once check 3 has passed.
  5. Each check gates only its own steps:
     - **Gmail check fails:** skip every Gmail step.
     - **LinkedIn check fails or hits a sign-in wall:** skip every logged-in LinkedIn step (messages, Open to Work, Easy Apply, feed) and use the public guest search instead. Never type a password or sign in for them.
     Put "browser check failed: <which>" at the top of the report. If the wrong account shows (another person's), stop all browser work for this run.
- **Device ids (28 Nov 2026):** one Chrome profile can show under two or more device ids at once (an old one stays listed after the extension reconnects), and both work. Another Chrome profile on this PC is signed in to the Gmail of someone outside the three people (device 65c80b54 on 28 Nov): never use it; check 3 is what keeps it out, so never skip it. When a person's window is closed their profile disconnects, so ask for each person's Chrome window to stay open (minimised is fine).
- **Visible work (28 Nov 2026):** the session's tab group sits behind the window's active tab, and Chrome stops drawing hidden tabs, so screenshots time out and the user sees nothing. In interactive runs the user wants to watch and verify: bring the person's window up at its normal size (never maximise; keep VS Code visible) and switch it to the working tab (restore the window, then Ctrl+<tab number> via PowerShell `SendKeys`), and check `document.visibilityState` is `visible` before relying on screenshots.
- **Tabs:** open a second tab only when a step needs two pages at once, and close it as soon as that step is done. If a screenshot times out or the page reports a 0x0 viewport, the window is minimised: open a fresh tab with `tabs_create_mcp`, close the old one, and carry on in the new one.
- **Tab cleanup, before finishing (always, even when the run stops early or a step fails):** call `tabs_context_mcp` and close every tab in your group with `tabs_close_mcp`. A Gmail tab with a compose window open shows a "Leave page?" prompt and won't close (25 Nov 2026): confirm "Message sent" first, or discard the draft, then close it. Never close tabs outside your group; they belong to the person. Each run used to leave a Gmail window open, and the pile-up ran this 8 GB PC out of memory (fixed 28 Nov 2026).

## LinkedIn pacing (every sweep, every person)
All three people's sweeps run from this PC, so LinkedIn sees them as one visitor: the public `jobs-guest` endpoints are limited by internet connection, not by account. Sicily's 7:00 sweep on 28 Nov 2026 hit HTTP 429 after about 23 back-to-back calls and stopped.
- **Pace:** wait 4 to 5 seconds between LinkedIn calls (search pages, `jobPosting/<id>`, `typeaheadHits`, logged-in pages). Never fire calls in a loop without the wait, and never run them in parallel.
- **Budget:** at most about 60 LinkedIn calls per run. Spend them on the best leads first: alert-email roles, then the person's main search strings, then the wider loops.
- **Call less:** drop job ids already in `jobs.link` before fetching a description; fetch descriptions only for titles that pass the first screen; search back only to the run's window (`f_TPR=r<seconds since the window start>`, at least `r86400`), not a fixed week; read the LinkedIn job alert emails in Gmail before searching, since they list roles without any LinkedIn call.
- **On a 429 or error page:** wait 60 seconds and try once; on a second failure wait 5 minutes and try once more. If it still fails, stop using LinkedIn for this run and **carry on with every other step** (Naukri, Indeed, careers pages, PhD boards, tailoring, summary). List the roles left unread in the report and read them first next run. Never treat a LinkedIn block as a reason to end the sweep.
- **Logged-in pages are not a way round it.** Reading descriptions in the signed-in tab counts against the person's own account; use it only for a handful of roles, slowly. A restricted account costs more than a missed role.

## Scheduled runs
`C:\Users\sicil\tools\run-sweep.ps1 -Person <person> [-Job improve-loop]` is run by Task Scheduler:
- **Sweeps, daily:** "Sicily job sweep" (07:00), "Xavier job sweep" (09:00; four a day until 29 Nov 2026), "Shamna job sweep" (12:00).
- **Learning loops, every 2 days** (daily until 29 Nov 2026; rejections don't arrive fast enough to need more): "Sicily improve loop" (08:30) and "Xavier improve loop" (10:30) from 30 Nov, "Shamna improve loop" (13:30) on the days in between, from 29 Nov.
These times are **IST (GMT+5:30)**, this PC's clock. `SCHEDULE.md` gives them in GMT for the London PC; update it whenever a time changes. Logs go to `C:\Users\sicil\job-logs\<person>-<job>-<stamp>.log`. It shares `job-lock.ps1`, so only one Claude job runs at a time on this 8 GB PC.
- A scheduled run ends the moment you stop replying, so never finish while an Agent you started is still running: wait for its result, then finish the step. Run Agents in the foreground in scheduled runs.
- Xavier's daily sweep runs the core steps plus one block (`run-sweep.ps1` passes `block=<name>`, rotating by day; see **Run plan** in `xavier-sweep.md`), so every block runs every 4 days. About 5 Claude runs a day in all, down from about 12.

## Run summary row (every sweep and learning loop, 2 Dec 2026)
**No summary emails and no WhatsApp posts.** They cost a lot of usage (composing in Gmail, attaching PDFs, checking the To field) and repeated what the database already holds. Each run's report now goes into one `automation_log` row, which the tracker's **Run summaries** page shows for each person (https://xaavi99.github.io/Xavier-job-tracker/). At the end of the run, insert it with `sb_insert.py`:
- `kind='other'`, `status='done'`, `profile` = the person's `defaultDbProfile`, `title` = `Sweep summary` or `Improve loop`.
- `details`: one or two plain sentences, the headline of the run. Xavier's sweep still starts it with `block=<name>;`.
- `payload`: JSON in this shape. Leave out empty lists, keep each string to one short line, and give `job_id` wherever there is one, so the page links to its CV and letter:
```
{"run": "sweep" | "improve-loop", "block": "feed", "minutes": 18,
 "counts": {"new_jobs": 3, "prepared": 1, "queued": 2, "replies": 0, "rejections": 0, "linkedin_calls": 55},
 "problems":  ["browser check failed: Gmail", "..."],
 "not_done":  [{"step": "3c junior search", "reason": "LinkedIn budget used"}],
 "replies":   ["RINA closed Inspection Senior RBI Engineer; job 192 set to Closed"],
 "waiting":   ["Easy Apply: Osbit, Mechanical Engineer (job 627)"],
 "new_jobs":  [{"job_id": 625, "company": "Skyborn", "role": "O&M Development Engineer", "tier": "A", "why": "one line"}],
 "prepared":  [{"job_id": 628, "company": "bp", "role": "Pressure Systems Integrity Engineer", "ats": 53}],
 "to_confirm": ["Have you used SQL, Power BI or SAP?"],
 "deadlines": [{"job_id": 595, "company": "South West Water", "role": "...", "deadline": "2026-12-05"}],
 "skipped":   ["KBR Principal Consultant: too senior"],
 "next_first": ["step 3c junior search"]}
```
The learning loop adds `"rejections": [{"company", "role", "reason"}]`, `"rules": {"added": [], "changed": [], "dropped": []}`, `"test": {"job", "score", "failed": []}` (or `"test skipped: nothing changed"` in `not_done`) and `"missing": [top 3 questions]`. An open `**Open, needs applying:**` item goes in `problems`.
- Use the same step names in `not_done` from run to run (the page counts how often each step is left out). Never mention another person in a row.
- If a run stops early (usage limit, crash, lock), `run-sweep.ps1` writes a `Run stopped` row itself, with no Claude usage.

## Keeping usage down (2 Dec 2026)
All runs on this PC and all Claude use on the London PC share one usage allowance (same Claude account, confirmed 2 Dec 2026), so heavy work on either PC cuts what the other can do. From 28 to 30 Nov five scheduled runs stopped at once with "You've hit your session limit", and on 29 Nov two sweeps used up a whole 5-hour window. Everything a run reads stays in its context and is paid for again on every later step, so:
- **Tailoring is the big cost.** At most 3 tailored sets per sweep, with lean agent prompts (`tailor-application.md` step 2). The learning loop only runs its test application when something changed.
- **Read pages small.** Open pages exactly as each sweep's steps say (same pages, order and pacing). This rule changes only how much comes back: when a page is long (a feed, an inbox, a results list), return just the fields the step needs (ids, titles, dates, a trimmed description), filtering in the page with `javascript_tool` if that's simpler. Reading a loaded page sends nothing to the site, so it never adds to rate limits. Never use JavaScript to fetch extra pages: every page load counts against **LinkedIn pacing**.
- **No screenshots in scheduled runs** unless a step fails and you need to see why. Each one is costly, and nobody is watching.
- **Don't re-read.** Read each instruction or profile file once per run. Don't fetch a job already in `jobs.link`.
- **Interactive sessions:** start them on Sonnet (`/model sonnet`) and switch to Opus only to write or review a CV or letter. Use `/clear` between unrelated tasks. Turn on the visible, screenshot-heavy mode (**Visible work**, above) only when the user wants to watch.

## Tailoring in scheduled runs
Every CV and letter a sweep prepares goes through the full `tailor-application.md` method, including the ATS scorer and critical-review agents. **Never estimate an ATS score yourself or skip the review to save time.** Prepare fewer instead, and leave the rest first in line for the next run. A set without a real score and review doesn't count as prepared. From 23 to 28 Nov 2026 most sweeps estimated the score and skipped the review.
- **Writing is always done on Opus.** Sweeps run on Sonnet to search, but every drafting, revision and review agent is launched with `model: "opus"` (the ATS scorer, which only counts keywords, runs on Sonnet since 2 Dec 2026) (step 2 of `tailor-application.md`). Never write or edit a CV or letter in the sweep's own Sonnet context, beyond applying the reviewer's listed fixes. Quality comes before volume (28 Nov 2026).
- **Deadlines first:** prepare hot jobs that close soonest before newer finds.

## Database inserts
Insert every row with `python C:/Users/sicil/tools/sb_insert.py <table> <rows.json>` (one object or a list). It prints the new ids. Never put `id` in a row: the helper assigns it, catching up the id counter on `automation_log` and `applications` and using max(id) + 1 on `jobs`, which has no counter. Runs that set ids by hand kept the `automation_log` counter behind from 25 to 27 Nov 2026, so every plain insert failed.
