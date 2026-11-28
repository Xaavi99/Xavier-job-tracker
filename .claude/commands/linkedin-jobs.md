---
description: DRAFT, still being taught by Xavier. Find jobs on LinkedIn in the person's own Chrome that match their master CV, newest and with the fewest applicants first, and record the best fits in the tracker.
---

# /linkedin-jobs

DRAFT: Xavier is teaching this one step at a time (started 5 Nov 2026). `/daily-sweep` step 3 stays the live method until he confirms this is finished.

## Hard rules

- Use only the person's own Chrome profile. Never mix profiles.
- This skill finds and records jobs. It never opens an apply form or submits anything. Easy Apply goes through `/send-approved`, with Xavier's yes in chat.
- Never claim a skill the person lacks. For Xavier: no CMMS experience, and no UK driving licence yet (test about Dec 2026).

## Match to the master CV (Xavier, 5 Nov 2026)

Read the master CVs at the start of every run. Every job must match them, not just LinkedIn's idea of the profile:
- `profile/uk/cv-offshore-wind-om.md` (the Master CV in the tracker)
- `profile/uk/cv-reliability.md` (the Reliability Master CV)

**Keep:** reliability, asset integrity, risk-based inspection, root cause analysis, maintenance strategy and planning, offshore wind O&M, predictive maintenance, marine and offshore.

**Drop:** software roles (Site, Database, Systems or Market Data Reliability), finance "asset management", and senior, lead, principal or head roles. LinkedIn's matches include plenty of these. Check hands-on trade and technician roles against the ad.

## Steps from Xavier (5 Nov 2026)

1. Open the logged-in LinkedIn Jobs page (`https://www.linkedin.com/jobs/`) in the person's Chrome.
2. Ignore LinkedIn News.
3. Click **Load more**, and **Show more** under Jobs recommended for you, every time they appear. Show more opens the full results list.
4. Scan the jobs that match the profile, looking for those **just posted** with **very few applicants**. Rank these first.

### How to scan the full list

- The results list `https://www.linkedin.com/jobs/search-results/?origin=QUALIFICATION_BOARD_FEED_MIXER_LANDING&showHowYouFit=HOW_YOU_FIT` shows up to 25 jobs a page and only loads cards as they scroll. Scroll the list inside each page before reading it, then click **Next**. Without scrolling, a test captured only 59 of about 300 jobs.
- Run the loop as a background promise and poll it, because one call times out after 45 seconds.
- Cards show the age ("Posted 2 hours ago") and "Be an early applicant". The exact applicant count is only in the job's detail pane, so open the shortlisted jobs to read it.
- **Don't trust the "Be an early applicant" badge.** In the test, Arup showed the badge and "2 hours ago", but its detail pane said "Reposted 2 hours ago, over 100 people clicked apply". Always read the detail pane, and count "Reposted" as old.
- A keyword search opens the top result, which may be a different job (a Premier Foods search opened Tate & Lyle). Check the company and title before recording the count.
- This list follows the location in LinkedIn's job preferences, and in the test it was almost all London. Use the search steps below for the rest of the UK and abroad.

## Current steps (from /daily-sweep step 3)

1. Search each title in the logged-in search: `https://www.linkedin.com/jobs/search/?keywords=<terms>&geoId=<geo>&f_AL=true&f_TPR=r604800`, Easy Apply first. Geo IDs: UK 101165590, UAE 104305776, Netherlands 102890719, Norway 103819153, Saudi Arabia 100459316, Qatar 104170880, Singapore 102454443, Australia 101452733.
2. Search the UK, then Europe, the Gulf, Singapore and Australia.
3. Click each card and wait for its details to load. Cards have no links, so wait until the detail pane has `a[href*="/jobs/view/<currentJobId>"]` before reading the title.
4. Read the full ad on the public job page (`uk.linkedin.com/jobs/view/<id>`), because the in-app pane often fails to load.
5. Skip software roles and repeats already in `jobs`.
6. Screen against the CV, and record any gaps in `notes`.
7. Record how new the job is and how many have applied. A job is **early** if posted in the last 48 hours, showing "Be among the first 25 applicants", or with fewer than 25 applicants. Put early jobs first.
8. Add fits to the tracker. Easy Apply jobs get a tailored CV and are queued for `/send-approved`. Other jobs are marked Hot.
