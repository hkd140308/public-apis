# Course checks: R02-T034 to R02-T038

**Student:** Hemant Kumar (2601010153) · **Branch:** `student/2601010153`
**Source under test:** `README.md` at the pinned commit `2676ca49d557ef14a0f478311506dae947639028`

These are five small checks for the public-apis catalogue. They need Python 3 and nothing else (standard library only, no API keys). Each one runs offline.

| Task | Script | Section | What it checks | Evidence |
|---|---|---|---|---|
| R02-T034 (1/5) | `r02-t034.py` | Jobs (L1696) | Category placement, repeated headings, Index consistency | [`work/r02-t034/`](../../work/r02-t034/) |
| R02-T035 (2/5) | `r02-t035.py` | News (L1851) | Required fields, plus an evidence table against official docs | [`work/r02-t035/`](../../work/r02-t035/) |
| R02-T036 (3/5) | `r02-t036.py` | Vehicle (L2651) | Offline fixture test suite (network disabled) | [`work/r02-t036/`](../../work/r02-t036/) |
| R02-T037 (4/5) | `r02-t037.py` | Games & Comics (L1260) | Failure classification, HEAD to GET fallback, removal policy | [`work/r02-t037/`](../../work/r02-t037/) |
| R02-T038 (5/5) | `r02-t038.py` | Science & Math (L2110) | Table syntax, heading hierarchy, ordering | [`work/r02-t038/`](../../work/r02-t038/) |

## Running

```bash
python3 tools/course_checks/r02-t034.py --self-test
python3 tools/course_checks/r02-t035.py --self-test
python3 tools/course_checks/r02-t036.py --self-test
python3 tools/course_checks/r02-t037.py --self-test
python3 tools/course_checks/r02-t038.py --self-test
```

Each `--self-test` prints PASS or FAIL for every check. It exits **0** only when all checks pass and **1** otherwise. To make sure the tests can actually fail, I broke the code on purpose in a scratch copy: I disabled the value and padding rules and the ordering key in `catalogue.py`, and changed the MOVE and 429 labels. All five self-tests then exited 1.

Without `--self-test`, a script checks the real README. Pass `--rev 2676ca49…` to read the pinned version, or `--readme PATH` to read another file.

## Layout

```
tools/course_checks/
  catalogue.py            shared parser: sections, rows, links with (), accepted values
  r02-t03X.py             one script per task
  fixtures/r02-t03X/      offline fixtures for each self-test
work/r02-t03X/            evidence: self-test log, check output, findings (README.md)
```

## Rules every check follows

* **No link is removed because one automated request failed.** None of these checks deletes a row. A removal is recommended only for a missing resource that a person has confirmed and recorded with evidence (`work/r02-t037/manual.json`).
* **Keywords only raise questions.** A keyword match puts an entry under REVIEW. A category move is proposed only from a decision that cites the resource's actual subject and its source URL.
* **Evidence before change.** A metadata change needs a source URL, an observed value and the status `confirmed`. Conflicting or unverified evidence never produces a change.
* **Edits move rows; they do not rewrite them.** Proposed re-orderings keep every row byte for byte, including non-English text and Markdown links.
* **Ordering follows the repository's own rule.** That rule comes from `scripts/validate/format.py`: case-insensitive `str.upper()`, so non-ASCII initials such as `Å` sort after `Z`.
