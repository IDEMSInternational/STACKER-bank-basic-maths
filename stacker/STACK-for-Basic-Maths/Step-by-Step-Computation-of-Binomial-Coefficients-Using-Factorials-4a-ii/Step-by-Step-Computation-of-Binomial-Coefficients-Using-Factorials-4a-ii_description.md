GOAL: Evaluate a binomial coefficient minus an integer multiple of another, both of the form n choose n-2, using factorials.
DESCRIPTION: The student sees C(n1, n1-2) - constant·C(n2, n2-2), for example C(20,18) - 2·C(9,7), and types the value in one algebraic box.
STRUCTURE: One part, one box `ans1`, one tree `prt1`.
RANDOMIZATION: `constant` is 2 to 6. `n1` is (5 to 14) times `constant`, so it is between 10 and 84. `n2` is 7 to 11. `k1` = n1-2 and `k2` = n2-2.
ANSWER TESTS: Algebraic equivalence with binomial(n1,k1) - constant·binomial(n2,k2); decimals are allowed.
FEEDBACK: The right value scores 1. The value (n1-constant·n2)+(k1-constant·k2), treating the coefficients like matrix entries, scores 0 with the same long message about matrices. Anything else scores 0. Penalty 0.1. The worked solution evaluates each coefficient through its factorials, multiplies by the constant and subtracts.
KEYWORDS: binomial coefficients; factorials; the formula n! over k!(n-k)!; multiplying by a constant, binomial coefficient, n choose k, factorial, combinations, compute, multiple, difference

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
