# Metadata — top/STACK-for-Basic-Maths/Simplification-of-rational-expressions-in-partial-fractions-1-8-a-c-copy.xml

## Entry 1 — community bank seed

- **Source:** IDEMS's Moodle course "STACK for Basic Maths", a Moodle XML export of 2026-11-27.
- **Title:** Simplification of rational expressions in partial fractions: 1.8 a,c (copy)
- **Licence:** not stated.
- **Changed:** written out import-safe; plan written by code.

## Entry 2 — quality pass (STACKER issue #74, 2026-11-27)

- **Changed:** 5 of the 66 deployed variants removed (seeds 1362221502, 1775421315, 1948555507, 418768918, 1890385004)
- **Why:** on those the question variables fail (Division by zero), so a student given one gets a broken question; the other 61 run
- **Checked:** STACKER's tools/check_open_bank.py before: grading problems; after: passes, with warnings.

## Entry 3 — description written from the question

- **Changed:** the description written from the whole question by Claude Opus (tools/describe_by_hand.py): what a student sees and does, its marking and its notes; a rough quality of 3 of 5 (quality/review.jsonl).
- **Why:** each question should have a full description like the one the pipeline writes, the basis for the search (Michele, 2026-11-28).
