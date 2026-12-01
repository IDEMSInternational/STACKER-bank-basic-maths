# Metadata — top/STACK-for-Basic-Maths/Simplification-of-rational-expressions-in-partial-fractions-1-8-a-c.xml

## Entry 1 — community bank seed

- **Source:** IDEMS's Moodle course "STACK for Basic Maths", a Moodle XML export of 2026-11-27.
- **Title:** Simplification of rational expressions in partial fractions: 1.8 a,c
- **Licence:** not stated.
- **Changed:** written out import-safe; plan written by code.

## Entry 2 — quality pass (STACKER issue #74, 2026-11-27)

- **Changed:** 4 of the 66 deployed variants removed (seeds 1791595496, 89132778, 1026629760, 741682731)
- **Why:** on those the question variables fail (Division by zero), so a student given one gets a broken question; the other 62 run
- **Checked:** STACKER's tools/check_open_bank.py before: grading problems; after: passes, with warnings.

## Entry 3 — its copies removed (STACKER issue #74)

- **Changed:** nothing in this question. Its copies, the same text, variables and grading, were removed:
  - basic-maths: `STACK-for-Basic-Maths/Simplification-of-rational-expressions-in-partial-fractions-1-8-a-c-copy-2` (the same file)
- **Why:** one copy of each question in the banks STACKER reads (Michele, 2026-11-28). This one was kept: in the index, its check level, then its fixes, tests and variants (tools/community_duplicates.py).

## Entry 4 — description written from the question

- **Changed:** the description written from the whole question by Claude Opus (tools/describe_by_hand.py): what a student sees and does, its marking and its notes; a rough quality of 3 of 5 (quality/review.jsonl).
- **Why:** each question should have a full description like the one the pipeline writes, the basis for the search (Michele, 2026-11-28).
