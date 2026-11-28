---
description: Search Google's Jobs tab in the person's own Chrome using the method Xavier taught on 5 Nov 2026, read the full ads, skip repeats, and add the best fits to the tracker. Also used by step 6c of /daily-sweep.
---

# /google-jobs

Find jobs on Google's Jobs tab that fit the person's CV. Taught by Xavier on 5 Nov 2026.

An optional argument overrides the search list, for example `/google-jobs asset integrity engineer` or `/google-jobs reliability engineer Manchester`.

## Hard rules

- Use only the person's own Chrome profile (Xavier, Shamna and Sicily each have their own). Never mix profiles.
- This skill finds and records jobs. It never applies, and never sends or submits anything.
- Never claim a skill the person lacks. For Xavier: no CMMS experience, and no UK driving licence yet (test about Dec 2026).

## The steps

1. **Open Google** in a new tab in the person's Chrome.
2. **Search with `jobs in UK` after the title**, for example `mechanical reliability engineer jobs in UK`. This is what makes Google show the Remote, Job type and Date posted filters and the Choose area link.
3. **Use only the Jobs tab. Avoid the All tab completely** (Xavier, 5 Nov 2026), for finding jobs and for checking them. Always go straight there, with `udm=jobs` in every search:
   `https://www.google.com/search?q=<title>+jobs+in+UK+in+the+last+month&udm=jobs`
4. **Search the whole UK first, then cities for more options.**
   - `jobs in UK` covers the whole country. In the 5 Nov 2026 test, a Manchester search found jobs the UK search missed, so always run at least London and Manchester for the top reliability search.
   - For more results, click **Choose area** and pick a city, or search `<title> jobs near <city>`. Picking a city gives a different set of jobs. Choose area offers London, Manchester, Birmingham, Glasgow and Edinburgh, and the list changes after you pick one.
5. **Read the cards.** `get_page_text` returns about 10 cards per page, each with title, company, location, "via <source>", age and salary. Scroll to load more.
6. **Open the ad for each likely job.**
   - Search the exact title, company and town with `udm=jobs`, then click the first card at about (280, 376) in a 767x639 window. Sponsored results can push the card down, so check the panel opened on the right job.
   - Click every **Show full description** element on the page, as the first one found is often not the open panel. Then read the text and the "Apply on ..." links. Only the first few links belong to the open job, because later ones can be for other jobs.
   - `javascript_tool` output cuts off at around 1,000 characters. To read a whole ad, put the description and links into a single `<article>` on the page, then use `get_page_text`. Navigate away afterwards, because this replaces the page.
7. **Skip repeats.** Check `jobs` for the employer in the person's profile, then compare role and location. The same job can appear under a recruiter's name or a different nearby town, so flag near matches rather than adding them.
8. **Screen against the CV**, using the rules below.
9. **Add the fits to the tracker** (see below), then report what was added, what was skipped and why, and anything to check.

## What to search (Xavier)

**Search titles come from the master CVs** (Xavier, 5 Nov 2026). Read both at the start of every run, so the list follows any change to the CV:
- `profile/uk/cv-offshore-wind-om.md` (the Master CV in the tracker)
- `profile/uk/cv-reliability.md` (the Reliability Master CV)

Take titles from each CV's headline, its job titles and its Key Skills. Never search for something the CV can't back up.

He is a mechanical engineer who works with assets and machines, so every search must say so. A plain `reliability engineer` search returns mostly software roles, so add `mechanical` or `asset`. `process reliability engineer` also returned only software roles when tested on 5 Nov 2026, so don't use it.

The list these CVs give as of 5 Nov 2026, in order:
1. `mechanical reliability engineer` (Reliability CV headline)
2. `asset reliability engineer` (BPCL job title)
3. `asset integrity engineer` (BPCL job title)
4. `offshore wind O&M engineer` (Wind CV headline)
5. `predictive maintenance engineer` (Wind CV headline; most results are hands-on, so screen hard)
6. `risk based inspection engineer` (Reliability CV headline; few results, mostly senior)
7. `mechanical maintenance engineer` (Xavier asked for the maintenance side; screen hard, as most are hands-on)

For other people, use their own master CV: Shamna `applications/shamna-naukri-profile/cv.md`, Sicily `applications/sicily-naukri-profile/cv.md`.

Graduate and trainee schemes are low priority for Xavier, so don't lead with them.

## Search wording rules

- **Keep it short:** one title plus `jobs in UK`.
- **Don't use long strings or minus words.** `asset reliability engineer maintenance rotating equipment jobs in UK -software -site` returned no jobs at all. OR queries also return nothing.
- **Never search `O&M` alone.** Google ignores it and shows general mechanical and building services jobs. Add a sector (`offshore wind O&M engineer`) or spell it out (`operations and maintenance engineer`), though the spelled-out version mostly returns site maintenance jobs at gyms and clubs.
- **Date posted: last 2 weeks** (Xavier, 5 Nov 2026). Google only offers Yesterday, Last 3 days, Last week and Last month, and typing `in the last 2 weeks` breaks the search (5 results, one of them 24 days old). So add `in the last month` to the search, for example `asset integrity engineer jobs in UK in the last month`, then drop any card older than 14 days. This also removes most undated listings, including the expired ones. Any card still without a date follows the missing dates rule below.

## Screening

**Drop:**
- Software roles: "Site Reliability", "Infrastructure" or "Network Reliability" in the title.
- Senior, lead, principal or head roles, or a salary that clearly signals one.

**Check before adding:**
- **Maintenance roles:** many are shift or fitter jobs needing hands-on trade experience. Add only if the ad fits an engineer with his background.
- **Requirements he doesn't meet:** a driving licence, GWO certificates, CMMS use, years asked or security vetting. A gap doesn't rule a job out, but record it in `notes` so he sees it before applying.

**Don't trust the card alone:**
- **Salaries:** Talents By StudySmarter listings often show the same £36k to £60k range, which may be an estimate. Use the salary in the ad, or say it's unconfirmed.
- **Missing dates:** some cards have no "days ago" label, mostly on Talents By StudySmarter. Treat these as possibly closed. A Southern Water ad found this way on 5 Nov 2026 had expired in August 2025. Check the other "Apply on ..." links on the card for a dated or employer version of the ad, and if none confirms the job is still open, don't add it to the tracker (Xavier, 5 Nov 2026). Mention it in the report as skipped.
- **Passport rules:** some ads require a UK passport for SC clearance (BES Marine Condition Monitoring Engineer did). Xavier's nationality is Indian, so skip those.
- **Re-posts:** JobLeads, Learn4Good, Talent.com and Talents By StudySmarter re-post other sites' jobs, sometimes after they have closed. Prefer the employer's own page for the link. If you can't find it, use the re-post and say so in `notes`.

**Read the ad, not the title:**
- Titles can mislead. A "Proactive Reliability Engineer" card at Finsbury Food was really a hands-on PPM Engineer job, and a Salford "Reliability Engineer" needed an apprentice-trained fitter on shifts.
- The same ad can appear under several names and towns (that Salford job also showed as Energy Jobline, Manchester). Treat these as one job.
- The company on a card can be wrong (the Salford card showed the job title as the company).
- Don't add a job just because the test found few. Reporting that nothing new fits is a valid result.

## Adding to the tracker

Insert into `jobs` using the Supabase service role key from `.env.local`. Take the next `id` after the current highest.

| Field | Value |
|---|---|
| `status` | `Interested` |
| `profile` | The person's profile, usually `uk` for Xavier's UK roles |
| `track` | `industry` |
| `tier` | `C` unless there is a reason to rank it higher |
| `role`, `company`, `location` | From the ad |
| `link`, `source_url`, `apply_url` | The best link found, employer's own page first |
| `jd_text` | Short factual summary of the duties and requirements |
| `notes` | Source as `job board (Google Jobs via <source>)` or `company site (Google Jobs via <source>)`, date found, closing date if given, and any gaps |
| `hot`, `hot_reason`, `action_needed` | For the strongest fits only |

Follow the house style in anything written: British spelling and no em dashes.
