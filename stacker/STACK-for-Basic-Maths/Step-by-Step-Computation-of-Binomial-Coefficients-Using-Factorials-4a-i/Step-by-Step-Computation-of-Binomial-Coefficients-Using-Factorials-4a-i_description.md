GOAL: Evaluate the difference of two binomial coefficients of the form n choose n-2, using the factorial formula.
DESCRIPTION: The student sees C(n1, n1-2) - C(n2, n2-2), for example C(9,7) - C(8,6), and types the numerical value in one algebraic box.
STRUCTURE: One part, one box `ans1`, one tree `prt1`.
RANDOMIZATION: `n1` is 5 to 14 and `n2` is 7 to 11. `k1` = n1-2 and `k2` = n2-2. The result can be positive, zero or negative.
ANSWER TESTS: Algebraic equivalence with binomial(n1,k1) - binomial(n2,k2); decimals are allowed.
FEEDBACK: The right value scores 1. The value (n1-n2)+(k1-k2), which subtracts the top and bottom entries like a matrix, scores 0 with a long message saying that binomial coefficients are not matrices. Anything else scores 0 with no comment. Penalty 0.1. The worked solution states n!/(k!(n-k)!), evaluates both coefficients with their factorials written out, and subtracts.
KEYWORDS: binomial coefficients; factorials; the formula n! over k!(n-k)!, binomial coefficient, n choose k, factorial, combinations, compute, difference

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
