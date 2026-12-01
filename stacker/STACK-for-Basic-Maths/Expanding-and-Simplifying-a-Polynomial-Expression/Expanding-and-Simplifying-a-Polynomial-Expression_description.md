GOAL: The student expands (p·a + q)^3·(r·a + s) into a quartic in a.
DESCRIPTION: The student expands and simplifies the cube of a linear expression in a times another linear expression, e.g. (3a − 2)^3(4a + 5). There is one algebraic box for the polynomial.
STRUCTURE: One part with one box and one tree, `prt1`.
RANDOMIZATION: `aa` is in −5..5 and not 0. `bb` is in −6..6, not 0 and not `aa`. `coef1` is in −5..5, not 0 and different from `aa` and `bb`. `coef2` is in 1..6, different from `aa`, `bb` and `coef1`. The power is fixed at 3.
ANSWER TESTS: The answer is `ta` = the expanded product. Node 0 uses the Expanded test, which checks only that the answer is multiplied out, not that it equals `ta`. Node 1 gives 0.5 to any answer equivalent to the product that is not expanded.
FEEDBACK: An expanded answer scores 1. An equivalent unexpanded answer scores 0.5, with a hint to use the distributive law. Anything else scores 0. The worked solution writes the cube as three factors, expands it, multiplies by the second bracket term by term and gives the result. The penalty is 0.1.
KEYWORDS: expanding brackets; cube of a binomial; distributive law; collecting like terms; polynomials, expand, simplify, polynomial, cube of a binomial, distributive law, like terms, quartic, binomial expansion

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
