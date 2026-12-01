GOAL: The student counts presentation teams drawn from men and women under "exactly", "at most" and "at least" conditions, using products and sums of nCr.
DESCRIPTION: A work group has `men` men and `women` women, and `numtot` of them give a presentation. Four parts, each a whole number in an algebraic box: how many groups with (1) exactly 1 man, (2) exactly 2 men, (3) at most 3 men, (4) at least 2 men and at least 2 women.
STRUCTURE: Four independent parts shown together, one tree each (`prt1` to `prt4`); the worked solution reuses parts 1 and 2 in part 3.
RANDOMIZATION: `men` and `women` are whole numbers from 6 to 10; `nummen` is 3 or 4 and `numtot` is `nummen`+2 or `nummen`+3, so the team has 5 to 7 people. `nummen` is used only to build `numtot`.
ANSWER TESTS: (1) C(`men`,1)C(`women`,`numtot`-1); (2) C(`men`,2)C(`women`,`numtot`-2); (3) the sum for 0 to 3 men; (4) C(`women`,2)C(`men`,2)C(`men`+`women`-4,`numtot`-4). All by algebraic equivalence, so any expression with the right value counts.
FEEDBACK: Right or wrong only (1 or 0); penalty 0.1. The worked solution explains each count.
KEYWORDS: combinations; multiplication principle; adding disjoint cases; exactly, at most and at least conditions, combinations, nCr, counting, selection, committee, at most, at least, men and women, group

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
