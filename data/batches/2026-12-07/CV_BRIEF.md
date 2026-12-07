# CV + message brief (Sonnet), run 2026-12-07

Repo: C:\Users\r3d_flzp\Desktop\job-search (Windows). Run python with env PYTHONUTF8=1.
Read first: PROFILE.md, context/1_skills_projects_base.md (rules: no invented experience), SEARCH.md section 3b,
one existing example pair: cv/content/job_web_https___justjoin.it_job-offer_n-ix-junior-automation-qa-with-python--poznan-testing.json.

Two target jobs (full posting text is in data/part_2026-12-07_0.jsonl / _1.jsonl, scores in data/scored_2026-12-07_*.jsonl):
1. id `justjoin:xberry-robotics-engineer-wroclaw-python` — xBerry, Robotics Engineer, Wrocław (base: Engineering, language = posting language).
2. id `himalayas:https://himalayas.app/companies/talenttekpro/jobs/junior-full-stack-enineer` — TalentTekPro, Junior Full-stack, remote (base: IT_EN).

For each:
- safe id = id with every char outside `A-Za-z0-9_-.~@+:` replaced by `_`, then `:` replaced by `_`.
- Write cv/content/job_<safe id>.json from the matching cv/content/base_<Engineering|IT>_<PL|EN>.json: adjust role line, profile/summary and skill order to the posting's requirements. Only facts present in the base files / context. Set "file" to a human name like Denis_Gruszkiewicz_CV_xBerry_Robotics_PL.pdf.
- Build: `python tools/cv/build_cv.py cv/content/job_<safe id>.json` (writes cv/out/<file>). Must be 1–2 pages, check output says OK.
- Copy the PDF to tracker/cv/tailored/<safe id>.pdf.
- Message (≤1000 chars, PL and/or EN by posting language, no promise of attachments, mention schedule: flexible hours; from March 2027 at most 1–2 office days in Wrocław / remote, część etatu OK) → add to data/messages.json as {"<id>": {"PL": "...", "EN": "..."}} (keep existing entries; JSON must stay valid).
Do not apply anywhere, do not type personal data into websites.
Reply: files written, page counts, and 2 lines per job on what you emphasised.
