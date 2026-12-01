GOAL: The student multiplies out three linear factors in x into a cubic.
DESCRIPTION: The student expands and simplifies (coef1·x + aa)(coef2·x + bb)(coef3·x + cc), e.g. (2x − 3)(5x + 4)(7x + 2). There is one algebraic box.
STRUCTURE: One part with one box and one tree, `prt1`.
RANDOMIZATION: `aa` is in −4..4, not 0. `bb` is in −5..5, not 0 and not `aa`. `cc` is in 2..6, not `aa` or `bb`. `coef1` is 1..5, `coef2` = coef1 + 1..6 and `coef3` = coef2 + 1..4, so the leading coefficients increase.
ANSWER TESTS: The answer `ta` is the expanded cubic. Node 0 uses the Expanded test, which checks only that the answer is multiplied out, not that it equals `ta`. Node 1 gives 0.5 to any equivalent answer that is not expanded.
FEEDBACK: An expanded answer scores 1. An equivalent unexpanded answer scores 0.5, with a hint to use the distributive law. Anything else scores 0. The worked solution multiplies the first two brackets, then multiplies by the third. The penalty is 0.1.
KEYWORDS: distributive law; expanding brackets; collecting like terms, expand, product of brackets, cubic, simplify, distributive property, polynomial

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
