GOAL: The student counts unordered selections with nCr in two short word problems.
DESCRIPTION: Two word problems, each with one answer box for a whole number. (1) A coach picks a team of `choice1` players from `total1` candidates, all able to play every position: how many different teams? (2) A juice shop offers `total2` fruits and each juice is a combination of `choice2` of them: how many different juices? The student types a number (or any expression with that value, such as binomial(20,11)).
STRUCTURE: Two independent parts shown together, each with its own tree (`prt1`, `prt2`); neither depends on the other.
RANDOMIZATION: `total1` is a whole number from 15 to 29 and `choice1` from 11 to 13; `total2` from 5 to 8 and `choice2` from 2 to 4. No condition is needed, since the pool is always larger than the selection.
ANSWER TESTS: Part 1: binomial(`total1`,`choice1`); part 2: binomial(`total2`,`choice2`). Both by algebraic equivalence, so any expression with the right value counts; decimals are refused.
FEEDBACK: Right or wrong only (1 or 0), with no recognised mistakes; penalty 0.1 per extra try. The worked solution names nCr for each part and gives its value.
KEYWORDS: combinations; binomial coefficient nCr; order does not matter, combinations, choose, binomial coefficient, nCr, selection, team, juice, counting

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
