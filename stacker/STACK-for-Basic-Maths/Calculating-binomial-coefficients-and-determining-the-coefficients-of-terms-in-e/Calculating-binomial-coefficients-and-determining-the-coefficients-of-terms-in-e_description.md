GOAL: Use the binomial theorem to find the coefficient of a given x^p y^q term in the expansion of (ax+by)^n, with b negative.
DESCRIPTION: The student finds the coefficient of x^p y^q in the expansion of (ax − |b|y)^(p+q), for example x^3y^5 in (6x − 2y)^8, and types a number in one algebraic box.
STRUCTURE: One part, one tree `prt1`.
RANDOMIZATION: `a` is an integer from 3 to 7, `b` is −1, −2 or −3, `power_x` (p) is from 2 to 4 and `power_y` (q) from 3 to 6.
ANSWER TESTS: `ta1` = C(n, q)·a^p·b^q, read from the full expansion. Any equal value counts as right.
FEEDBACK: Node 1 is meant to catch a "binomial coefficient treated as a matrix" mistake, but it compares the answer with `n1` − `n2`, and `n2` is never defined, so no number can match it. The worked solution states the theorem, picks r = q, computes C(n, q) from factorials, and multiplies out to the term and its coefficient.
KEYWORDS: binomial theorem, binomial coefficients, factorials, powers of negative numbers, binomial theorem, binomial coefficient, expansion, coefficient, factorial, combinations

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
