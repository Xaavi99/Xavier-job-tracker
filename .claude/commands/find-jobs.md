---
description: Search for new matching roles/studentships across all three tracks and add them to one person's job tracker
argument-hint: "<xavier|sicily|shamna> [industry|europe|phd] (track optional, omit to run all three)"
---

Run the job discovery pipeline for one person's job tracker across its tracks. Argument: $ARGUMENTS. The first word is the person (`xavier`, `sicily` or `shamna`); if it is missing, ask who it is for rather than guessing. If one of `industry`/`europe`/`phd` follows, run only that track; otherwise run all three that have a defined scope (see step 0, a profile may not use all three). Do this yourself step by step, and do not skip steps or ask for confirmation mid-way unless something is actually ambiguous.

## 0. Load context
- Resolve the person in `people.json` and follow the never-mix rules in `CLAUDE.md`. Set `$PROFILE` = their `defaultDbProfile` (for Xavier's `europe` track use `europe`, for his `phd` track `phd`; for Sicily's `phd` track `sicily-phd`), and `$PROFILE_DIR` = `dbProfiles[$PROFILE]`. Read and write only that person's folder and rows.
- Read `$PROFILE_DIR/background.md` **in full** — this is the only source of truth for this profile's target roles, domain, and location scope per track. Some profiles don't use all three tracks (a track section may say "not used for this profile" — skip it, don't invent a scope for it). Read `$PROFILE_DIR/cv.md` (industry/europe) and `$PROFILE_DIR/cv-phd.md` (phd) if that track is in scope. If a needed CV file still contains only placeholder text, warn the user at the end but continue using `background.md` alone.
- Read `.env.local` for `SUPABASE_SERVICE_ROLE_KEY`. If it's empty, stop and tell the user to complete `SETUP.md` step 5 first.

## 1. Fetch existing tracker rows (for dedupe)
```
curl "https://nthonxtycsyplkmpwjrh.supabase.co/rest/v1/jobs?select=company,role,link,track&profile=eq.$PROFILE" \
  -H "apikey: <service role key>" \
  -H "Authorization: Bearer <service role key>"
```
Filtered to `$PROFILE` — each profile's tracker is independent, so the same external role can legitimately appear in more than one person's list without counting as a duplicate. Keep `(company, role, link, track)` in memory for dedupe in step 4. Service role key bypasses RLS — local use only, never expose it in `index.html` or commit it.

## 2. Discovery subagents (one per track being run)
For each track actually in scope for `$PROFILE` (per `background.md` — skip any track that file says isn't used for this profile), launch a `general-purpose` Agent (fresh, not a fork) with a self-contained prompt containing:
- The full text of that track's section from `$PROFILE_DIR/background.md` — target roles, seniority, domain, and location scope all come from there, not from any assumption baked into this command.
- Instruction: search general boards (LinkedIn Jobs, Indeed, Glassdoor) plus whichever sector-specific boards, national job boards, or company career pages are actually relevant to the domain and locations described in that section — pick boards suited to the industry and geography named there (e.g. a UK offshore-wind search and an India-based refining/asset-integrity search call for entirely different boards; use judgement, don't default to one profile's boards for another). For a `phd` track, search FindAPhD, jobs.ac.uk, and university department funding/studentship pages instead of general job boards — location is secondary to research fit there.
- **Company career pages before job boards.** Roles often appear on the employer's own site first. Start with the target employer list in `$PROFILE_DIR/target-employers.md` (if it doesn't exist yet, build it from `background.md` and the employers already in the tracker, save it, and tell the user), check each employer's careers page directly, then move on to the boards.
- **Recency.** Prioritise roles posted in the last week and note the posted date in `jd_text`. A strong match that is a week or more old is still worth adding, especially in niche fields; never drop a Tier A role for age alone, only when it is closed.
- **Anonymous listings** ("confidential client", "leading operator", recruiter ads with no employer): search a distinctive sentence from the ad in quotes. It often finds the employer's own posting, sometimes with more detail or a different salary range. If found, record the real employer and link to their posting; keep the recruiter link in `notes`.
- **Source.** Return a `source` for every candidate: `company site`, `job board (<name>)`, `referral (<name>)` or `recruiter (<agency>)`.
- If the section says something like "weight X first, then also search Y" (e.g. a home city/country weighted first with wider search beyond it), follow that ordering — surface results from the weighted-first scope but don't exclude the rest.

Each agent returns a structured list per candidate: `role, company, location, link, source_url, source, posted, jd_text` (jd_text = a few sentences summarizing actual requirements, not just the search snippet). Cap each track at ~15-25 candidates. Run all requested tracks' discovery agents in parallel (single message, multiple Agent calls).

## 3. Dedupe
Drop any candidate matching an existing row from step 1 by `link`, or by `(company, role, track)` if the link differs but both match closely.

## 4. Fit-scoring
For each remaining new candidate, compare its `jd_text` against the relevant profile file(s) — `$PROFILE_DIR/background.md` + `cv.md` for `industry`/`europe`, `background.md` + `cv-phd.md` for `phd`. Assign:
- `tier`: `A` (strong direct match), `B` (adjacent/plausible fit), `C` (stretch/loosely related)
- `notes`: one grounded sentence explaining *why*, referencing the profile's actual background from `background.md`'s "Why this person is a fit" section — real, specific facts (past roles, certifications, concrete project results) — not generic filler.

Do this yourself directly (it's reasoning over text, not search) rather than spawning another subagent, unless the combined candidate list is large enough that batching through a subagent is clearly faster.

## 5. Insert new rows
**Insert with `python C:/Users/sicil/tools/sb_insert.py jobs <rows.json>`** (see **Database inserts** in `CLAUDE.md`). The `jobs.id` column has no auto-increment default, and the helper assigns the next free id itself, so leave `id` out of the rows. The older manual method, kept for reference:
```
curl "https://nthonxtycsyplkmpwjrh.supabase.co/rest/v1/jobs?select=id&order=id.desc&limit=1" \
  -H "apikey: <service role key>" -H "Authorization: Bearer <service role key>"
```

For each new, scored candidate, POST to Supabase with the service role key, setting `id` to the next unused integer and `track` to the track it came from:

```
curl -X POST "https://nthonxtycsyplkmpwjrh.supabase.co/rest/v1/jobs" \
  -H "apikey: <service role key>" \
  -H "Authorization: Bearer <service role key>" \
  -H "Content-Type: application/json" \
  -H "Prefer: return=minimal" \
  -d '{"id":<next int>,"role":"...","company":"...","location":"...","tier":"A","status":"Interested","date":"","notes":"...","link":"...","referral":false,"track":"industry","source_url":"...","jd_text":"...","discovered_at":"<ISO timestamp now>","profile":"$PROFILE"}'
```

**Every row records its source.** `source_url` is always set, and `notes` always starts with `Source: <company site | job board (name) | referral (name) | recruiter (agency)>.` Set `"referral": true` for referrals.

Batching multiple candidates into a single POST with a JSON array body works too — just give each element in the array its own sequential `id`.

## 6. Report
Report to the user: how many new roles were added per track, broken down by tier within each, and call out the top 2-3 standout matches overall by name with a one-line reason. Add a **source review**: from all of `$PROFILE`'s rows, count jobs by source (from the `Source:` note, or inferred from `source_url` for older rows) and how many of each reached `Interview` or `Offer`. Name the source producing the most interviews and suggest putting more search time there; if no row has reached interview yet, say so and show counts only. Remind them the live tracker will show them next time they open/refresh the page (after signing in), under the `$PROFILE` profile card, filterable further by the track pills.
