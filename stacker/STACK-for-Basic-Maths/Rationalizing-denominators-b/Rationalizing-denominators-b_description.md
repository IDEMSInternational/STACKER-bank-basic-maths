GOAL: The student rationalises a square root over a whole number plus that square root by multiplying by the conjugate.
DESCRIPTION: "Rationalize" √b_1/(b_2 + √b_1), for example √3/(1 + √3); the student types the result into one algebraic box.
STRUCTURE: A single part with one tree (`prt1`).
RANDOMIZATION: `b_1` is 2, 3, 5, 6 or 7 and `b_2` is 1..4; the denominator b_2^2 - b_1 is never zero.
ANSWER TESTS: The key `ta` is (b_2√b_1 - b_1)/(b_2^2 - b_1) as Maxima simplifies it, compared with EqualComAss, so only that shape (up to order) is accepted. Mark 1 or 0; penalty 0.1.
FEEDBACK: No mistakes are recognised. The worked solution multiplies by the conjugate and shows the result.
KEYWORDS: surds; conjugates; difference of two squares; rationalising denominators, rationalise, rationalize, denominator, surd, conjugate, square root

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
