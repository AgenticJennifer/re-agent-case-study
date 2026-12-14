# Evidence for the case study

These are the rubric and results files from the 2026-12-13 cold-start re-runs, copied from the eval folder the day they were written. The rubric was written before any run. Each verdict quotes the transcript line (`Ln`) it rests on.

| File | What it is | Source md5 (as written) | Published md5 |
|---|---|---|---|
| `RUBRIC.md` | Pass criteria for all 8 cases, written before run1 | `af5974f09e1a24d8bc901b91ad02e27f` | same (unchanged) |
| `results-2026-12-13.md` | Run1: 7 of 8 PASS, case 5 FAIL | `83d7bad0a1ca83ba6e77b823363128b4` | `f8c17420355293dbbec65b7a4ad5ae4b` (redacted, see below) |
| `results-2026-12-13-run2.md` | Run2, after the case 5 fix: 7 of 8 PASS, case 8 FAIL (fallback model) | `74bdbac6460bc2efa676334b42b94368` | same (unchanged) |

## Redactions

Only `results-2026-12-13.md` was changed, and only in harness defect 3. Each change is marked `[redacted: …]` in the text:

1. The owner's personal form of address, quoted from the agent's replies, was replaced.
2. Three absolute home-folder paths were shortened to `~`. One of them also contained the username inside a memory folder name, which is now `[redacted]`.

Nothing else was changed: no verdict, criterion, number or timestamp.

## Cited but not published

- **Per-case transcripts** (`case-N/transcript.jsonl`), `hub-calls.log`, `fixtures.md5` and the fixtures themselves. The transcripts carry the owner's private configuration, so the `Ln` citations here cannot be checked from this repository.
- **The agent's CLAUDE.md** and its backup from before the case 5 fix (`agent-CLAUDE.md.before-case5-fix`, md5 `954b1d5eae19abe9052dba33c5da7393`). The fix itself is quoted in full in `results-2026-12-13-run2.md` and in the case study.
- **The 2026-11-30 executor transcript.** The case study's `L`*n* citations for that run point into it.

In `results-2026-12-13-run2.md`, the path `../2026-12-13/` refers to the run1 folder. In this repository, `RUBRIC.md` sits in this same folder.
