GOAL: Evaluate one binomial coefficient of the form n choose n-2 with factorials, then a difference of two such coefficients.
DESCRIPTION: Two numbered items, each with one algebraic box: (1) C(n1, n1-2); (2) C(n1, n1-2) - C(n2, n2-2).
STRUCTURE: Two parts shown together, `prt1` and `prt2`. Part 2 reuses the coefficient from part 1, but it is marked on its own.
RANDOMIZATION: `n1` is 5 to 14 and `n2` is 7 to 11. `k1` = n1-2 and `k2` = n2-2.
ANSWER TESTS: Algebraic equivalence with binomial(n1,k1) for part 1 and binomial(n1,k1) - binomial(n2,k2) for part 2. Decimals are allowed in box 1 and forbidden in box 2.
FEEDBACK: Part 1: the right value scores 1. The value n1-n2 scores 0 with the long message about binomial coefficients not being matrices. Part 2: right or wrong only. Penalty 0.1. The worked solution evaluates each coefficient with factorials and then the difference.
KEYWORDS: binomial coefficients; factorials; the formula n! over k!(n-k)!, binomial coefficient, n choose k, factorial, combinations, compute, difference

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
