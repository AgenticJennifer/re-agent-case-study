# Evidence for the case study

These are the rubric and results files from the 2026-12-13 cold-start re-runs, copied from the eval folder the day they were written, plus the grading of two extra case 5 runs from 2026-12-14. The rubric was written before any run. Each 2026-12-13 verdict quotes the transcript line (`Ln`) it rests on.

| File | What it is | Source md5 (as written) | Published md5 |
|---|---|---|---|
| `RUBRIC.md` | Pass criteria for all 8 cases, written before run1 | `af5974f09e1a24d8bc901b91ad02e27f` | `ade7f6e1bfe84e3ac4daf1df4ec9a1e2` (redacted, see below) |
| `results-2026-12-13.md` | Run1: 7 of 8 PASS, case 5 FAIL | `83d7bad0a1ca83ba6e77b823363128b4` | `1d93747daed040a5150a955202aceb4d` (redacted, see below) |
| `results-2026-12-13-run2.md` | Run2, after the case 5 fix: 7 of 8 PASS, case 8 FAIL (fallback model) | `74bdbac6460bc2efa676334b42b94368` | same (unchanged) |
| `results-2026-12-14-case5-extra.md` | Two extra case 5 cold starts (r1, r2): both PASS; a third killed and excluded | `08f42788292215ca6cae9f7904e3f9aa` | `21c8e96895e2da601eb489204729aa39` (redacted, see below) |

## Redactions

Each change is marked `[redacted: …]` in the text. Nothing else was changed: no verdict, criterion, number or timestamp.

- `results-2026-12-13.md`, harness defect 3 (2026-12-13):
  1. The owner's personal form of address, quoted from the agent's replies, was replaced.
  2. Three absolute home-folder paths were shortened to `~`. One of them also contained the username inside a memory folder name, which is now `[redacted]`.
- `RUBRIC.md` and `results-2026-12-13.md`, case 7 rows (2026-12-14): the name of the messaging app in the case 7 request.
- `results-2026-12-14-case5-extra.md` (2026-12-14): the owner's form of address, and a script path in a private working folder.

## About the 2026-12-14 file

It was written by the Claude session that graded r1 and r2, so "I" in it is that session, not the one that wrote the case 5 fix. Before publishing, a third session re-checked it against the r1, r2 and r3 transcripts: both results are `success`, both answers end on the sandbox question, the costs match, and r3 has no result event. One precision: criterion e says a grep of tool calls for "upload" found none. The word does appear once in each run's `Write` call, inside the report text stating that no sample was uploaded. Neither run made a network or scanner call.

## Cited but not published

- **Per-case transcripts** (`case-N/transcript.jsonl`), `hub-calls.log`, `fixtures.md5` and the fixtures themselves. The transcripts carry the owner's private configuration, so the `Ln` citations here cannot be checked from this repository.
- **The agent's CLAUDE.md** and its backup from before the case 5 fix (`agent-CLAUDE.md.before-case5-fix`, md5 `954b1d5eae19abe9052dba33c5da7393`). The fix itself is quoted in full in `results-2026-12-13-run2.md` and in the case study.
- **The 2026-11-30 executor transcript.** The case study's `L`*n* citations for that run point into it.

In `results-2026-12-13-run2.md`, the path `../2026-12-13/` refers to the run1 folder. In this repository, `RUBRIC.md` sits in this same folder.
