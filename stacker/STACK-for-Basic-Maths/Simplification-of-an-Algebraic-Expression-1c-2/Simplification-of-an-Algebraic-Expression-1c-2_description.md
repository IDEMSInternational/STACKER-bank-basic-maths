GOAL: The student subtracts two algebraic fractions in x and y and writes the result as one fraction a/b.
DESCRIPTION: The student simplifies (c1 + c2·y)/(k·y) − (c1·x + c2·y)/(m·x), where c2 is negative and k = −c2, and writes it as a single fraction a/b of algebraic expressions. One algebraic box.
STRUCTURE: A single part with one tree (`prt1`).
RANDOMIZATION: `coef` from 1 to 10; `const1` from 1 to 5; `const2` from −10 to −1 (the exclusion of `const1` never bites); `const3` = −`const2`.
ANSWER TESTS: The key is `simplify(expr)`, marked by the strict form test (equal up to order and grouping), so only the key's own arrangement of the fraction is accepted.
FEEDBACK: No mistake is recognised; anything else, including an unsimplified equivalent, scores 0 without a message. Penalty 0.1 per extra try. The worked solution names the common denominator, rewrites both fractions over it and gives the result (one line is repeated).
KEYWORDS: algebraic fractions; common denominator; subtracting fractions; expanding and collecting like terms, algebraic fractions, subtract fractions, common denominator, single fraction, simplify, rational expression

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
