---
description: Generate a tailored, ATS-scored CV and cover letter (or PhD personal statement) for one tracked job
argument-hint: <company name or job id>
---

Generate tailored application materials for one tracked job. The target job is: $ARGUMENTS (a company name or numeric id, optionally followed by a person: `xavier`, `sicily` or `shamna`). **The job's own `profile` decides whose materials these are** (see step 0 and the never-mix rules in `CLAUDE.md`), never a global setting.

**Non-negotiable constraints, apply to every subagent prompt below:**
- **No fabrication.** Restructure, reorder, and re-emphasize real content from `$PROFILE_DIR/cv.md`/`cv-phd.md` and `background.md` only. Never invent a skill, tool, certification, metric, or experience. If the JD wants something the profile doesn't have, omit it or bridge from a genuinely adjacent real skill — never claim it outright. **When bridging, lead with the transferable evidence, not the gap.** Open on the closest real project/tool/result from `background.md` or the CV that maps to what the JD wants, and name the specific thing they haven't done afterward, briefly, if at all — never open a sentence with "I haven't / I don't have / I'm not going to pretend." The gap can still be acknowledged; it just isn't the first thing a reader or ATS keyword pass hits.
- **Sound like them, not like AI.** Pass `$PROFILE_DIR/voice-notes.md` to every drafting subagent in full — it has their real register plus a hard list of AI-tell phrasing to avoid (em dashes as connectors, "furthermore/moreover," "leverage/utilize," passion-as-adjective, rule-of-three padding, repeated sentence patterns). Enforce it, don't just mention it.
- **Genuine interest in the target domain, shown not claimed.** No "I am passionate about X." Show it through the specific real reasons in `$PROFILE_DIR/background.md`'s "Why this person is a fit" section (and `personal-statement.md` for PhD tracks) — each profile has its own concrete motivations/story there; use theirs, not a generic one.
- **ATS-parseable.** Standard section headers (Profile/Experience/Education/Skills, not creative labels), no tables/columns/graphics, dates in a consistent format, acronyms spelled out at least once (e.g. "Risk-Based Inspection (RBI)"), JD keywords mirrored verbatim wherever they honestly match the profile's real experience.
- **Placeholders, not omissions or guesses.** When the JD needs a fact only the user can supply or confirm (licence, certificate expiry, availability date, a gap explanation, the official name of a course), write a highlighted placeholder instead of dropping it or guessing: `==[CONFIRM: ...]==` (requirement the CV doesn't state and claiming it would be risky), `==[DATE: ...]==` (a needed date or expiry), `==[DETAIL: ...]==` (a real fact missing the specifics a recruiter expects), `==[GAP: Mon YYYY to Mon YYYY, ...]==` (a gap of 3+ months between roles), `==[CHECK: ...]==` (a term or certificate name that can't be verified). The sentence must still read correctly once the placeholder is resolved. Use the same placeholder text in the CV and cover letter, so one answer fixes both. A placeholder is never a way to sneak in a claim: if the profile clearly lacks something (e.g. CSWIP 3.4U, Dutch), it stays an honest gap, not a CONFIRM.
- **UK conventions.** No photo, declaration, signature, date of birth or "References available on request" line. Named academic referees are fine as a plain line ("Referees: Prof. Jin Wang and Dr Alireza E. Majd, Liverpool John Moores University"). Right to work is stated in the header in words, not implied. Present tense for the current role only, past tense for everything else. Date ranges keep the existing format (en dash allowed per voice-notes.md), consistently.
- **Plain-language outcomes.** Write every bullet so a non-specialist recruiter could follow it: lead with what changed because of the work (an interval extended, a risk found, a plan delivered, a number), then the technical method. If an achievement only sounds impressive because of jargon, rewrite it around the outcome. Keep the technical terms the role demands (they are ATS keywords), just not as the whole point of the sentence.
- **Single-column CV.** No tables, text boxes, columns or graphics for core content. Contact details sit in the body, not in a header or footer.
- **Profile section stays short.** 3-4 sentences, roughly 50-70 words — a recruiter skims a CV in seconds, and a dense paragraph doesn't get read. Every sentence must carry a real fact, skill, or JD keyword. Cut connective/narrative scene-setting ("that work covered...", "that foundation already includes..."), not the substance — if a JD term (e.g. a specific tool or technique the JD asks for that the profile is honestly bridging from adjacent experience) appears nowhere else in the CV, keep it in the trimmed Profile rather than cutting it for length; check before finalizing that no JD keyword present in the untrimmed draft has been dropped from the CV entirely. Lead with the strongest direct match to the JD, not chronological scene-setting.

## 0. Find the job and its person
- Read `.env.local` for `SUPABASE_SERVICE_ROLE_KEY`. If empty, stop and point to `SETUP.md` step 5.
- Fetch the job. If a person was given, add `&profile=in.(<their dbProfiles keys>)` so only their jobs match:
```
curl "https://nthonxtycsyplkmpwjrh.supabase.co/rest/v1/jobs?select=*&or=(company.ilike.*<query>*,id.eq.<id>)" \
  -H "apikey: <service role key>" \
  -H "Authorization: Bearer <service role key>"
```
  If nothing matches, or the matches span more than one job or more than one person, list them (id, person, company, role) and ask which one.
- From the matched row, set:
  - `$PROFILE` = its `profile` (null means `uk`);
  - `$PERSON` = the person in `people.json` whose `dbProfiles` contains `$PROFILE`;
  - `$PROFILE_DIR` = `dbProfiles[$PROFILE]`;
  - `$SENDER` and `$PREFIX` = that person's `letterSender` and `filePrefix`.
  If no person owns `$PROFILE`, stop and say so.
- From here on, read and write only `$PROFILE_DIR/` and `$PERSON/applications/`. Never draw a fact from another person's folder.
- Read `$PROFILE_DIR/background.md` and `$PROFILE_DIR/voice-notes.md` (needed for every track). Sicily also has `sicily.md`, her master data, which wins on any conflict.
- Read `$PERSON/learnings.md` if it exists. It is written by `/improve-loop` from this person's rejections. Its **Rules now in force** apply to this application on top of everything below, and go to every drafting, scoring and review subagent. If a rule conflicts with a hard rule in this file (no fabrication, placeholders, no em dash), the hard rule wins.

## 1. Use the job row
Use `jd_text`, `link` and **`track`** from the row matched in step 0. If `jd_text` is empty (e.g. an old seed row from before this field existed), fetch the `link` and extract the actual requirements yourself before continuing.

## 1b. Requirement map (before any drafting)
Parse the JD into four lists:
- **Knockouts:** anything phrased as must / minimum / required / valid / essential, right to work, licence, location or commute, years of experience, named certificates. These usually become screening questions.
- **Preferred:** preferred / ideally / desirable / a plus.
- **Keywords:** the exact nouns and phrases the JD uses for duties and skills, in the JD's own spelling.
- **Motivators:** what the employer is selling (route to chartership, offshore rotation, graduate rotations). Used in the profile and cover letter.

Then build a map, one row per knockout and preferred item:

| JD requirement | Type | Evidence in profile | Action |
|---|---|---|---|
| e.g. MSc in marine/mechanical | Knockout | MSc Marine and Offshore (Distinction) | State in headline + Key Qualifications |
| e.g. Full UK driving licence | Knockout | Not stated | `==[CONFIRM: Full UK driving licence]==` |
| e.g. CSWIP 3.4U | Knockout | Not held | Honest gap: name the closest real evidence, flag in report |

Also record two decisions from the JD:
- **Top 3 requirements:** the 2-3 requirements that matter most to this employer (usually the first knockouts plus the duty the ad repeats most). These drive the cover letter.
- **Letter type:** `full` only if the ad explicitly asks for a cover letter, covering letter, motivation letter or personal statement (or the portal has a required letter field); otherwise `short` (requirement-to-proof). Note the choice in the final report.

**Every knockout must end as evidenced, a placeholder, or an explicitly flagged honest gap. Never leave one unaddressed.** Also run a gap check on the source CV's dates: any gap of 3+ months between roles or study gets a `==[GAP: ...]==` unless `background.md` already explains it. Pass the map to every drafting subagent and the ATS scorer.

## 2. Generate CV + cover letter/personal statement (parallel)

**Model:** launch every subagent that writes or judges the wording (CV, letter, revision, reviewer) with `model: "opus"`, in every run, scheduled or not. The documents are what employers read, so they are always written and checked on the strongest model (28 Nov 2026, quality over volume). The ATS scorer (step 3) only counts keywords and checks structure, so it runs with `model: "sonnet"` (2 Dec 2026: Opus scoring used up the 5-hour usage window, and sweeps stopped with "You've hit your session limit"). If usage runs short, prepare fewer applications; never drop a writing agent to a weaker model or skip a step.

**Lean prompts (2 Dec 2026):** each subagent starts with nothing, so whatever it reads it pays for on every turn. Paste its inputs into the prompt and tell it not to open, search or list any other file, and to reply with only the output asked for. From `$PERSON/learnings.md` pass only the **Rules now in force** section (and **What we are missing** to the reviewer), never the whole file. Pass `jd_text` in full (the agents need the real ad), but never page dumps, logs or the sweep's notes.

### If `track` is `industry` or `europe`
**First check if this is a graduate scheme**: if the role title or `jd_text` says "graduate", "grad scheme", "graduate programme", "graduate trainee", or "early careers", use `$PROFILE_DIR/cv-grad.md` as the source CV instead of `$PROFILE_DIR/cv.md` — it leads with academic credentials rather than industry experience, which is the stronger opener for schemes that screen on academic performance first. Otherwise use `$PROFILE_DIR/cv.md` as normal, which leads with direct professional experience. Note the choice in the final report.

Read the chosen CV source file. If it's still just the placeholder, stop and tell the user to fill it in first.

**CV-tailoring subagent** — `general-purpose` Agent (fresh) with a self-contained prompt containing: the full chosen CV source file, full `$PROFILE_DIR/voice-notes.md`, the job's `jd_text`/role/company/location, and the constraints above (no fabrication, ATS-parseable, sound like them). Instruction: reorder bullets to surface the most relevant experience first, mirror the JD's own terminology only where it's an honest match. Also: (1) the bold headline line under the name follows the person's rules if they have one about headlines, otherwise it uses the JD's job title exactly; (2) the header line states right to work and any knockout items such as location or relocation; (3) if the JD has 2+ knockouts, add a short **Key Qualifications** section directly after the Profile that answers them point by point in the JD's order, using evidence or the map's placeholders. Answer only the knockouts the profile can evidence or a placeholder can resolve. Never write an honest gap ("not held", "no managerial role", "role asks for N years") into the CV or letter; leave it out and report it in the step 6 requirement map; (4) work each JD keyword in naturally at least once, never repeated artificially and never as hidden text; (5) order the skills so the JD's top priorities come first; (6) relabel a role only where the source duties support it. Output: complete tailored CV in Markdown, plus the list of placeholders used.

**Cover-letter subagent** — second `general-purpose` Agent (fresh) with: `$PROFILE_DIR/background.md`, full `$PROFILE_DIR/voice-notes.md`, the job's `jd_text`/role/company, the step 1b Top 3 and letter type, and the constraints above.

*Letter type `short` (the default):* a requirement-to-proof letter, about 120-180 words, in this shape:
```
Dear Hiring Manager,

I am applying for the <exact role title> role at <company>. <One sentence: headline qualification and the single strongest match.>

- <Their requirement, in the ad's words> → <my specific evidence: a named project, a number, an outcome>
- <Their requirement> → <my specific evidence>
- <Their requirement> → <my specific evidence>

<One or two sentences of practicalities: notice period, location or relocation, right to work, using the same placeholders as the CV.>

Yours sincerely,
<Name>
```
Use exactly the Top 3 from step 1b, two at minimum. Each evidence line must be concrete and checkable (what was done, on what, with what result), written in plain language with the outcome first. No generic claims ("strong communication skills"), no paragraph of motivation. The arrow is `→`, never an em dash.

*Letter type `full` (only when the ad asks for one):* one page, 5 to 6 short paragraphs: opening (role, headline qualification, single strongest match), recent experience mirroring the JD's duties, background in one paragraph, motivation tied to one JD motivator, practicalities (knockouts such as location, visa, licence, using the same placeholders as the CV, and weaknesses addressed directly), close. Concise and specific, referencing 1-2 concrete things about the company/role, connected to the profile's actual background as described in `background.md`'s "Why this person is a fit" section (real, concrete facts and numbers from there — not generic claims) where genuinely relevant. No filler. Output: complete cover letter in Markdown.

### If `track` is `phd`
Read `$PROFILE_DIR/cv-phd.md` and `$PROFILE_DIR/personal-statement.md`. If `cv-phd.md` is still placeholder-only, stop and tell the user to fill it in.

**Research CV subagent** — `general-purpose` Agent (fresh) with: full `$PROFILE_DIR/cv-phd.md`, full `$PROFILE_DIR/voice-notes.md`, the programme's `jd_text`/institution/supervisor names if known, and the constraints above. Instruction: restructure to foreground the research fit most relevant to this specific programme's stated focus, keep the research-interest framing (not a job-market CV). Output: complete Markdown CV.

**Personal statement subagent** — second `general-purpose` Agent (fresh) with: `$PROFILE_DIR/personal-statement.md`, `$PROFILE_DIR/background.md`'s dissertation/major-project section, full `$PROFILE_DIR/voice-notes.md`, the programme's `jd_text`/institution/named supervisors, and the constraints above. Instruction: mirror the existing throughline in `personal-statement.md` — a real limitation or open question from past work → this specific programme's stated research gap — write a new one grounded in what THIS programme actually researches, don't reuse the source `personal-statement.md` text verbatim for a different programme.

Run both subagents (CV + cover letter/personal statement) in parallel — single message, two Agent calls.

## 3. ATS scoring
Once the tailored CV text is back, launch a third `general-purpose` Agent (fresh) with: the tailored CV text, the job's `jd_text`. Instruction: act as an ATS keyword/structure matcher. Score 0-100 based on (a) how many of the JD's explicit required skills/qualifications appear verbatim or near-verbatim in the CV, (b) standard section structure and parseable formatting, (c) no missing critical hard requirements (e.g. a specific certification or years-of-experience the JD treats as mandatory). Use the step 1b map for (c): weights are keywords 60, structure 20, mandatory 20; each knockout that is evidenced costs 0, each one sitting on an unresolved placeholder costs 5 (it counts as partial until the user confirms it), and each honest gap costs 10. Return a JSON object: `{"score": <int>, "notes": "<2-3 sentences: what matched well, what's missing or weak, one concrete fix if score < 80>"}`. This is separate from a "how good is this candidate" judgment — it's specifically about ATS-style keyword/structure match.

## 4. Optimize if score is low
If `score` < 80, run one revision pass before saving anything — don't just pass the low score through to the report.

**CV-revision subagent** — `general-purpose` Agent (fresh) with: the tailored CV text, the job's `jd_text`, the ATS `notes` from step 3, the original chosen CV source file (`cv.md`/`cv-grad.md`/`cv-phd.md`), and the constraints from the top of this file (no fabrication, ATS-parseable, sound like them, Profile section length limit). Instruction: address each gap named in `notes` **only by surfacing real, already-true content from the source CV/`background.md` that step 2 left out or under-emphasized** — pull in a genuinely matching skill/tool/metric that exists but didn't make it into the tailored draft, mirror more of the JD's exact phrasing where it's an honest match, fix structural issues (section headers, formatting) the notes called out. Never invent anything to close a gap that's real (no matching experience exists) — if a required item genuinely isn't in the profile, leave it as a gap. Output: complete revised CV in Markdown.

Then re-run the same ATS-scoring subagent from step 3 on the revised CV to get an updated `{"score", "notes"}`. Run this optimize-and-rescore cycle **at most once** — take whatever the second score is (even if still < 80, since further gaps at that point are likely genuine and not fabricable) and use the revised CV as the final output going forward.

## 4b. Critical review: smooth, plain English (always, added 19 Oct 2026)
Run this on every CV and cover letter (or personal statement) after step 4 and before anything is saved, built or queued. The aim: a document any reader finds easy and pleasant to read, a recruiter with no engineering background as much as a hiring engineer.

**Reviewer subagent:** a fresh `general-purpose` Agent with the final CV, the letter, the job's `jd_text`, `$PROFILE_DIR/voice-notes.md` and the source CV (for fact checks). Its instruction: be a demanding editor, not a cheerleader. Read every sentence and report each problem as `{location, quote, problem, fix}` under these checks:
1. **Grammar and spelling:** errors, agreement, tense (present for the current role only, past for the rest), articles, punctuation, British spelling.
2. **Smoothness:** sentences that are clunky, run-on, stacked with clauses, or that a reader would have to read twice. Repeated words or openings in nearby lines. Abrupt jumps between sentences in the letter.
3. **Too technical:** any line that a non-specialist recruiter can't follow. Keep the JD's own terms (they are ATS keywords) but make sure each line says in plain words what was achieved. Spell out an acronym the first time. No more than one acronym-heavy phrase per bullet.
4. **Length and density:** bullets over about 30 words, Profile over 70 words, a letter paragraph over 4 sentences, filler that carries no fact.
5. **Tone:** confident and natural, like a capable person writing it themselves. Nothing stiff, salesy or AI-sounding (the voice-notes.md banned list, rule-of-three padding, "I am excited to"). No em dash.
6. **Accuracy:** every claim traces to the source CV or `background.md`. Flag anything that has drifted.
7. **Consistency:** the same job titles, dates, tool names and placeholder text in the CV and the letter.
8. **No self-flagged gaps:** never suggest a fix that adds a line admitting a gap ("I have not yet worked on...", "although I lack..."). If a gap needs addressing, the fix is a forward-looking line built on real evidence, or nothing. Flag any such line already in the text.

Then **apply every fix** yourself, keeping all facts and every JD keyword that honestly applies (check none was lost). If a fix touched a keyword line, re-run the step 3 ATS score; a review must not drop the score more than 3 points, so if it does, restore the keyword in a plainer sentence instead. Skip the re-score when no keyword line changed. Tell the reviewer in advance that every JD keyword that honestly applies must survive, so it simplifies the sentence around the keyword instead of dropping it. Run the reviewer **a second time** on the fixed version when the first pass found any major problem (accuracy, a self-flagged gap, a grammar error, a line a recruiter couldn't follow) or more than 5 issues in all; it should come back with nothing above a minor issue. When the first pass found only a few minor issues, apply them and don't run it again (2 Dec 2026, to save usage). If a real problem remains after two passes, list it in the report rather than looping.

Report a short **Review** line in step 6: how many issues were found and fixed by type (for example "grammar 3, smoothness 5, too technical 4"), and any left over.

## 5. Save output

**Local files** (for easy copy/paste or PDF conversion): write to `$PERSON/applications/<company-slug>-<role-slug>/cv.md` and `.../cover-letter.md` (or `.../personal-statement.md` for `phd`). Create the directory if needed.

**Database row** — insert into the `applications` table:
```
curl -X POST "https://nthonxtycsyplkmpwjrh.supabase.co/rest/v1/applications" \
  -H "apikey: <service role key>" -H "Authorization: Bearer <service role key>" \
  -H "Content-Type: application/json" -H "Prefer: return=minimal" \
  -d '{"job_id":<id>,"track":"<track>","profile":"$PROFILE","cv_content":"<full tailored CV markdown>","cover_letter_content":"<full cover letter/personal statement markdown>","ats_score":<int>,"ats_notes":"<notes>"}'
```
Escape the markdown content as valid JSON strings (newlines as `\n`, quotes escaped). Don't set `id` — it auto-increments.

**Tracker row pointers** — still update `jobs` so the UI's materials indicator works:
```
curl -X PATCH "https://nthonxtycsyplkmpwjrh.supabase.co/rest/v1/jobs?id=eq.<id>" \
  -H "apikey: <service role key>" -H "Authorization: Bearer <service role key>" \
  -H "Content-Type: application/json" -H "Prefer: return=minimal" \
  -d '{"cv_path":"$PERSON/applications/<slug>/cv.md","cover_letter_path":"$PERSON/applications/<slug>/cover-letter.md"}'
```

**Draft files:** build a draft with `python ../tools/build_cv.py <cv.md> <out.docx>` and `python ../tools/build_letter.py <cover-letter.md> <out.docx> "<recipient lines>" --sender $SENDER`. Always pass `--sender`, or the letterhead defaults to Xavier's name and contact details. Pass the recipient with real line breaks, not the two characters backslash n. Then convert to PDF with LibreOffice (`"C:/Program Files/LibreOffice/program/soffice.exe" --headless --convert-to pdf`). In drafts, placeholders render with a yellow highlight and the builder prints them. File names: `$PREFIX` + `CV_<Company>_<Role>.docx/.pdf` and `$PREFIX` + `Cover_Letter_<Company>_<Role>.docx/.pdf` (e.g. `Sicily_Sojan_CV_Remidio_Legal_Compliance_Associate.pdf`) in the job folder.

## 6. Report
Report to the user: the requirement map (knockouts only, one line each: evidenced / placeholder / honest gap), then an **Items to confirm** list, one numbered line per placeholder with its tag and every place it appears, e.g. `1. [CONFIRM] Full UK driving licence (CV header, Key Qualifications, cover letter para 5)`. Then the letter type used (short or full, and why), and the job's source (company site, job board, referral or recruiter; if the `jobs` row has no `source_url` or no "Source:" note, add it now). Then the ATS score (and, if step 4 ran, the before/after score so the improvement is visible), the step 4b **Review** line, a one-line reason for it, where the local files landed, and a 2-3 sentence summary of the angle each document took. Remind them these are drafts for review — nothing gets submitted automatically. If the final ATS score is still below ~70, flag the specific gap from `ats_notes` so they know what to look at before applying — at this point it's a genuine gap in the profile, not something the tailoring pass could fix without fabricating.

## 7. Resolve placeholders, then final build
When the user answers the Items to confirm list:
- **Confirmed with a value:** replace the placeholder with the value (in the CV and the cover letter).
- **Confirmed true:** remove the `==[TAG: ` / `]==` markers and keep the wording.
- **False:** delete the whole line or sentence; never soften it into a weaker claim. If it was a knockout, warn the user that the application may be screened out.
- **Unknown:** leave it, keep it on the list.

Update the markdown files and the `applications` row, re-run the ATS score if any knockout changed, and repeat until the list is empty. A draft with placeholders may be reviewed but **never submitted or sent**: `/send-approved` and the daily sweep must refuse any CV or letter that still contains `==[`.

**Final build:** `python ../tools/build_cv.py <cv.md> <out.docx> --final` and `python ../tools/build_letter.py <cover-letter.md> <out.docx> "<recipient>" --sender $SENDER --final`. Both refuse to build while any placeholder remains. Then convert to PDF and check:
- [ ] Zero placeholders, zero highlighted text, zero em dashes.
- [ ] Every fact traces to `cv.md` / `background.md` or a user confirmation.
- [ ] Every knockout is evidenced, or knowingly left as an honest gap the user has seen.
- [ ] Each JD keyword that honestly applies appears at least once.
- [ ] Present tense for the current role only; dates consistent; any 3+ month gaps explained or deliberately left.
- [ ] Single column, contact details in the body, standard headings.
- [ ] **ATS plain-text check:** convert the final .docx and .pdf to plain text (`soffice --headless --convert-to "txt:Text (encoded):UTF8" <file>.docx`, and `pdftotext -enc UTF-8 -layout <file>.pdf -` (pypdf is not installed on this PC)) and read the result top to bottom. Name and contact line first, every heading present and in order, every bullet and date intact, no text missing, merged or out of sequence. If anything is scrambled, the ATS will read it the same way: fix the layout and rebuild before sending.
- [ ] Every bullet leads with the outcome in plain language; jargon is there because the JD uses it, not to make the line sound bigger.
- [ ] Step 4b critical review re-run on the final text after placeholders were resolved (answers often add clumsy wording): no grammar errors, no sentence that needs reading twice, nothing a non-specialist can't follow.
- [ ] Cover letter matches the letter type from step 1b: short requirement-to-proof (2-3 arrow lines) unless the ad asked for a full letter.
- [ ] CV at most 2 pages, cover letter 1 page, no orphaned heading or a role split awkwardly across pages.
- [ ] File names follow the convention. Upload format: .docx for corporate ATS portals (Workday, Oracle, SuccessFactors, Taleo) unless they ask for PDF; PDF for email, LinkedIn Easy Apply and university portals.

Finish with a short note on anything the user could still strengthen.

## Learned fixes
- **2 Dec 2026 (usage):** from 28 to 30 Nov, five scheduled runs stopped with "You've hit your session limit". A full set was taking up to 9 Opus agents, each one reading whole files for itself. Now the ATS scorer runs on Sonnet, prompts are lean, the second review pass runs only when the first found something major, and sweeps prepare at most 3 sets a run. The writing and the reviewing stay on Opus.
- **30 Nov 2026 (Xavier, South West Water test):** a driving licence, DBS or availability placeholder is added only when the ad lists it as required or as a screening question. A company car or a DBS check at onboarding is a benefit or a later check, not a knockout. Pass the full ad text to the CV and letter agents, not a summary, so they can tell which it is.
- **23 Nov 2026 (Xavier, EDF test; from `/improve-loop`):** after step 0, check the job against the person's **Rules now in force** that screen jobs (level, adjacent sector without a named proof, Europe without sponsorship, and so on). If one rules it out, stop before drafting and tell the user which rule and why, unless they asked to build it anyway. In test mode, build it and report the screening result.
- **23 Nov 2026 (Xavier rule 2, Sicily rule 4):** a person's own rules override this file's tailoring style instructions, such as the step 2 line that makes the headline the JD's job title exactly, or section order. They never override the hard rules: no fabrication, the placeholder gate, no em dash, the never-mix rules.
- **24 Nov 2026 (Xavier, McDermott test):** pass the person's **Rules now in force** to the step 3 ATS scorer and the step 4 revision agent, and tell them never to add a line saying a tool or skill is new or not yet used, even to raise the score. Applied 25 Nov 2026 with the 4b keyword rule, the recipient line-break note (step 5) and Shamna's no-honest-gap rule for Key Qualifications (step 2).
- **25 Nov 2026 (Shamna, Farabi test):** letter bullet headings and Key Qualifications must not echo a JD duty the profile cannot evidence, and a code the profile only lists must not be described as work done ("practice"). Record the ATS score in the report, and explain any score below 80 as a genuine gap.
- **25 Nov 2026 (Shamna, Aramco test):** use the profile's own wording for letter bullet headings and Key Qualifications, not the JD's phrases, and state the degree once (Key Qualifications points to Education).
- **26 Nov 2026 (Xavier, Worley test; applied 27 Nov 2026):** in step 4b, tell the reviewer to keep the letter type from step 1b (a `short` letter keeps its arrow lines and stays 120 to 180 words). In step 2, when the person's rules limit the headline, put the allowed headline wording in the CV agent's prompt instead of only saying to follow the rules. Do not write a Key Qualifications heading that states a timing or level the profile does not confirm (for example "Graduated within the past 2 years"); put the dates in the line instead.
- **28 Nov 2026 (Xavier, SSEN Assistant Cable Engineer, 15:00 sweep):** the step 4b reviewer added "have not yet worked on cables, CDM or EPC contracts" to the letter, which breaks the no-honest-gap rule; the sweep had to rewrite it. Added check 8 to step 4b. Same day: every tailoring subagent now runs on Opus (step 2), so scheduled Sonnet sweeps no longer write the documents themselves.
