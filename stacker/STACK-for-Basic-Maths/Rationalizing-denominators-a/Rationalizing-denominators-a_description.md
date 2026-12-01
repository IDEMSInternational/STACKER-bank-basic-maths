GOAL: The student rationalises an integer over a whole number minus a square root by multiplying by the conjugate.
DESCRIPTION: "Rationalize" a1/(a_3 - √a_2), for example 2/(1 - √3); the student types the result into one algebraic box.
STRUCTURE: A single part with one tree (`prt1`).
RANDOMIZATION: `a_1` is a non-zero integer -5..5, `a_2` is 2, 3, 5, 6 or 7, `a_3` is 1..4; the denominator a_3^2 - a_2 is never zero.
ANSWER TESTS: The key `ta` is a1(a_3 + √a_2)/(a_3^2 - a_2) as Maxima simplifies it, compared with EqualComAss, so only that shape (up to order) is accepted. Mark 1 or 0; penalty 0.1.
FEEDBACK: No mistakes are recognised. The worked solution multiplies by the conjugate and shows the result.
KEYWORDS: surds; conjugates; difference of two squares; rationalising denominators, rationalise, rationalize, denominator, surd, conjugate, square root

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
