# Metadata — top/STACK-for-Basic-Maths/Use-rules-of-logs-to-write-an-equivalent-equation-to-the-one-given.xml

## Entry 1 — community bank seed

- **Source:** IDEMS's Moodle course "STACK for Basic Maths", a Moodle XML export of 2026-11-27.
- **Title:** Use rules of logs to write an equivalent equation  to the one given
- **Licence:** not stated.
- **Changed:** written out import-safe; plan written by code.

## Entry 2 — quality pass (STACKER issue #74, 2026-11-27)

- **Changed:** `logbase(b,a)` written `lg(b,a)`, the same arguments in the same order (also where the text tells the student what to type)
- **Why:** STACK no longer supports logbase (since 2019) and refuses to run the question's tests; lg is its replacement
- **Checked:** STACKER's tools/check_open_bank.py before: fails STACK's checks; after: passes, with warnings.

## Entry 3 — description written from the question

- **Changed:** the description written from the whole question by Claude Opus (tools/describe_by_hand.py): what a student sees and does, its marking and its notes; a rough quality of 4 of 5 (quality/review.jsonl).
- **Why:** each question should have a full description like the one the pipeline writes, the basis for the search (Michele, 2026-11-28).
