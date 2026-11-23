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
6. Summary emails go only to that person's `summaryEmailTo`, from their own Gmail.

## Learning from rejections
Each person has `<person>/learnings.md`. `/improve-loop <person>` writes it every day from their own rejection emails and a test application.
- Every sweep reads its **Rules now in force** before screening jobs, and skips or down-tiers roles the rules rule out.
- `/tailor-application` applies the rules to every CV and letter.
- Its **What we are missing** list is a set of questions for the person; never invent the answers.
- **At the start of every interactive session,** check each `<person>/learnings.md` for items marked `**Open, needs applying:**`. Scheduled runs can't edit `.claude/commands/`, so they leave those fixes for you. Tell the user what is waiting, apply each one that is sound, and relabel it `Applied <date>`.

## Browser check (every sweep, every `/send-approved` batch and every `/improve-loop`)
Read the person's `chrome` block in `people.json`.
- **`chrome` is null:** no Gmail, LinkedIn, messages, Easy Apply or summary email. Run the public job search only, and say so in the report.
- **Otherwise:**
  1. Run `powershell -File C:/Users/sicil/tools/open-chrome.ps1 -Person <person>`. It opens a window in their Chrome profile on their Gmail. It prints `NO CHROME PROFILE` when they have none.
  2. Call `list_connected_browsers`, then `select_browser` with their `deviceId`. If `deviceId` is null, try each connected browser in turn until check 3 passes, then write that id into `people.json`.
  3. Open `https://mail.google.com/mail/?authuser=<gmail>`. Gmail redirects to `/mail/u/<N>/` for that account, and the page title must contain their `gmail`. Use that `<N>` for every Gmail URL for the rest of the run. Never use a fixed `u/` number: the order changes whenever an account signs in or out (on 23 Nov 2026 Sicily's Chrome swapped to u/0 = Sicily, u/1 = Xavier).
  4. Open `https://www.linkedin.com/in/me/`. It must resolve to `/in/<linkedinSlug>/`. If `linkedinSlug` is null, record the slug it resolves to in `people.json` once check 3 has passed.
  5. Each check gates only its own steps:
     - **Gmail check fails:** skip every Gmail step, including the summary email.
     - **LinkedIn check fails or hits a sign-in wall:** skip every logged-in LinkedIn step (messages, Open to Work, Easy Apply, feed) and use the public guest search instead. Never type a password or sign in for them.
     Put "browser check failed: <which>" at the top of the report. If the wrong account shows (another person's), stop all browser work for this run.
- If a screenshot times out or the page reports a 0x0 viewport, the window is minimised: open a fresh tab with `tabs_create_mcp` and carry on there.
- Close every tab you opened before finishing.

## Scheduled runs
`C:\Users\sicil\tools\run-sweep.ps1 -Person <person> [-Job improve-loop]` is run by Task Scheduler:
- **Sweeps:** "Xavier job sweep" (03:00, 09:00, 15:00, 21:00), "Sicily job sweep" (07:00), "Shamna job sweep" (12:00).
- **Learning loops:** "Sicily improve loop" (08:30), "Xavier improve loop" (10:30), "Shamna improve loop" (13:30).
Logs go to `C:\Users\sicil\job-logs\<person>-<job>-<stamp>.log`. It shares `job-lock.ps1`, so only one Claude job runs at a time on this 8 GB PC.
