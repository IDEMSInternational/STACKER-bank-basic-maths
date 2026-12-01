GOAL: The student uses the laws of indices to write a quotient of numeric powers as var1^n·var2^m, keeping index form.
DESCRIPTION: This is the same task as the first version: write an expression such as (27^3·16^2·6)/(3^(−4)·2^9) in the form 3^n·2^m with integers n, m. There is one algebraic box.
STRUCTURE: One part with one box and one tree, `prt1`.
RANDOMIZATION: `var1` is 3 or 5 and `var2` is 2 or 4. `aa`..`ee` are 2..4 and `ff` is 8..10. The exponents are n = aa·cc + 1 + ee and m = bb·dd + 1 − ff.
ANSWER TESTS: The answer `ta1` = var1^pwr1·var2^pwr2 must match exactly up to order (EqualComAss, simplification off). A second node is meant to give 0.5 to the right value written as a single number (`node2` = simplify(`ta1`)).
FEEDBACK: The right form scores 1. The second node is meant to give 0.5 to an evaluated number, with "write the answer in index form, it should be ta1 and not node2". Otherwise the score is 0. The worked solution rewrites each number as a power of its base and collects exponents. The penalty is 0.1.
KEYWORDS: laws of indices; power of a power; negative exponents; multiplying and dividing powers with the same base, indices, exponents, laws of indices, simplify powers, negative exponent, index form

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
