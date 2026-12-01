GOAL: The student uses the index laws to reduce a quotient of products of powers of a and b to a single a^n·b^m.
DESCRIPTION: The student simplifies (ab·(b/a)^p1·b^p2) / (a^p3·(1/a)^p4·(1/b)^p3), where p1 is a negative integer, and writes it in the form a^n·b^m with integer n and m, for example a^5·b^(−3). One algebraic box.
STRUCTURE: A single part with one tree (`prt1`).
RANDOMIZATION: `aa` from 3 to 12, with the exponent `power1` = −`aa`; `power2` from 5 to 9; `power3` from 3 to 9 (used for both a^p3 and (1/b)^p3); `power4` from 4 to 12. No condition on the draw.
ANSWER TESTS: The answer is a^(1+aa−power3+power4)·b^(1−aa+power2+power3), as Maxima simplifies `num/den`; it is marked by the strict form test (equal up to order and grouping), so the answer must be the single product of two powers, not an unsimplified equivalent.
FEEDBACK: No mistake is recognised; anything else scores 0 without a message. Penalty 0.1 per extra try. The worked solution rewrites each bracket as a power, then shows the numerator and denominator and the result, without the exponent arithmetic.
KEYWORDS: laws of indices; negative exponents; power of a quotient; reciprocals, indices, exponents, laws of exponents, simplify, powers, negative powers, algebraic fraction

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
