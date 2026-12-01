GOAL: From a written-out series with terms a^(n-r) b^r, the student finds the rth term, counts the terms starting from r = 0, and writes the series in sigma notation.
DESCRIPTION: The student sees a series such as 3^14 + 3^13·5 + 3^12·5^2 + ... + 3·5^13 + 5^14, said to be the sum of a_r from r = 0 to n. (1) Write a_r in terms of r. (2) Say how many terms there are. (3) Write the series as sum(expression, variable, first, last); the syntax is explained with an example. Three algebraic boxes.
STRUCTURE: Three parts shown together, one tree each (`prt1` to `prt3`); part 3 can give follow-through credit from parts 1 and 2.
RANDOMIZATION: Base `aa` is 2 to 6, base `bb` is 2 to 6 other than `aa`, and `nn` is an even number from 12 to 26.
ANSWER TESTS: (1) `aa`^(`nn`-r)·`bb`^r; (2) `nn`+1; (3) sum(`aa`^(`nn`-r)·`bb`^r, r, 0, `nn`). All by algebraic equivalence.
FEEDBACK: Each tree shows its part's worked solution whatever the answer. Part 3 gives 0.5 for a sum built from the student's own formula with their own count as the number of terms ("consistent with your previous answers"), and 0.5 for running r up to `nn`+1 ("even though there are `nn`+1 terms, r goes up to `nn`"). Penalty 0.1.
KEYWORDS: sequences and series; general term; indices; counting terms from zero; summation notation, series, sequence, general term, sigma notation, summation, number of terms, powers, indices

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
