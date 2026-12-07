# Scoring brief (Sonnet), run 2026-12-07

Repo: C:\Users\r3d_flzp\Desktop\job-search (Windows). Read with the Read tool; write with python (encoding='utf-8') or the Write tool.

1. Read PROFILE.md, tools/search/SCORING.md (the rules — follow them exactly), context/1_skills_projects_base.md.
2. Input: data/part_2026-12-07_<N>.jsonl (one job per line with full text). Read EVERY posting in full and score it by hand per SCORING.md. No keyword scripts.
3. Output: data/scored_2026-12-07_<N>.jsonl, one JSON line per input row, exactly the fields SCORING.md lists
   (id, fit, schedule, track, level, format, office_days, flex_hours, cv, contract, schedule_evidence, why, red_flags). "why" in Russian.
   Every input id exactly once.
Key reminders: B2B-only => contract "b2b_only", fit <= 2. schedule needs a quote in schedule_evidence, else <= 5.
Remote job restricted to a country other than Poland/EU => schedule 0-2 and say so in red_flags.
Do not apply, do not open forms, do not type personal data anywhere. You may WebFetch a posting URL only if the text is empty/truncated and the decision depends on it.
Reply: file written, count, and the list of rows with fit>=7 AND schedule>=7 (id, title, company, fit/schedule).
