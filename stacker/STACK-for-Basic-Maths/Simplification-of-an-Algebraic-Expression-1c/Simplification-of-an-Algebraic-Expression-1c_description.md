GOAL: The student combines a difference of two algebraic fractions in x and y into a single simplified expression.
DESCRIPTION: The student simplifies (c1 + c2·y)/(k·y) − (c1·x + c2·y)/(m·x), where c2 is negative and k = −c2, and types the result. One algebraic box.
STRUCTURE: A single part with one tree (`prt1`).
RANDOMIZATION: `coef` from 1 to 10; `const1` from 1 to 5; `const2` from −10 to −1 (the exclusion of `const1` never bites, since `const1` is positive); `const3` = −`const2`.
ANSWER TESTS: The key is `simplify(expr)`; the tree uses the default algebraic-equivalence test, so any equivalent form gets full marks.
FEEDBACK: No mistake is recognised; anything else scores 0. Penalty 0.1 per extra try. The worked solution names the common denominator, rewrites both fractions over it and gives the result (one line is repeated).
KEYWORDS: algebraic fractions; common denominator; subtracting fractions; expanding and collecting like terms, algebraic fractions, subtract fractions, common denominator, simplify, rational expression, two variables

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
