# Triage brief (Haiku), run 2026-12-07

Repo: C:\Users\r3d_flzp\Desktop\job-search (Windows, use Read tool / python with encoding='utf-8').
Input: data/batches/2026-12-07/triage_in_<N>.jsonl (one job per line: id, title, company, location, type, salary, text).
Output: write ONLY data/triage_out_2026-12-07_<N>.jsonl, one line per input row:
{"id": "<same id>", "triage": "keep"|"drop", "reason": "<one short phrase>"}
Every input id must appear exactly once in the output.

Candidate: Denis, 22, Wrocław (Poland), PL citizen. Engineering student (robotics & automation, no diploma yet) + IT.
Languages: Polish, English, Ukrainian, Russian. NO German, NO French, NO other languages.
Wants: intern / trainee / working student / junior / entry-level in
 A) automation, robotics, PLC, mechanical/CAD design, test & validation, Industry 4.0;
 B) Python, AI/LLM automation, ML/data, QA/testing, IT support/helpdesk.
Location: Wrocław (onsite/hybrid), anywhere in Poland or EU if remote, or fully remote worldwide (incl. US time zones) if the job accepts candidates from Poland.
Contract: employment or mandate (UoP/UZ) or normal employee job. B2B-only/freelance contractor is NOT possible.

drop ONLY when clearly off:
- senior / lead / mid-level, or 3+ years experience required;
- non-technical role (sales, marketing, HR, finance, legal, customer success, recruiting, design-only/UX, account management);
- German/French/Dutch/other non-PL/EN language required (arbeitnow jobs in German text = drop);
- onsite/hybrid in a city outside Poland (e.g. Berlin, Munich, Tokyo, NYC office) — remote is fine;
- remote but restricted to a country other than Poland (e.g. "US only", "must reside in Canada", US citizenship/security clearance);
- B2B/freelance only;
- fully onsite full-time in a Polish city other than Wrocław with no remote/hybrid option;
- unrelated tech field (e.g. pure accounting software sales, nursing).
If in doubt -> keep. Do not score, do not open URLs, judge from the given text.
Reply with one line: file written, keep count, drop count.
