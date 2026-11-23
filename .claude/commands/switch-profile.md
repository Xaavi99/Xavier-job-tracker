---
description: Retired. Shows who owns which profile; commands now pick the person from the job itself.
---

`/switch-profile` was retired on 23 Nov 2026, when Xavier, Sicily and Shamna were split into their own folders. There is no global "active profile" any more:
- `/tailor-application` and `/interview` take the person from the job's own `profile` column through `people.json`;
- `/find-jobs` takes the person as its first argument;
- each person has their own sweep (`/xavier-sweep`, `/sicily-sweep`, `/shamna-sweep`).

When run, read `people.json` and list each person with their folder, their database profiles and whether their Chrome profile is set up. Change nothing.

To add a new person: copy `profile/_template/` to `<name>/profile/`, fill in the files, then add them to `people.json` and `build_letter.py`'s `SENDERS`.
