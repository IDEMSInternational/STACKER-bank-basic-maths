GOAL: The student rationalises a fraction with surd expressions on top and bottom by multiplying by the denominator's conjugate.
DESCRIPTION: "Rationalize" (c_2 - 3√c_1)/(c_3√c_1 + c_2), for example (2 - 3√5)/(√5 + 2); the student types the result into one algebraic box.
STRUCTURE: A single part with one tree (`prt1`).
RANDOMIZATION: `c_1` is 2, 3, 5, 6 or 7; `c_2` and `c_3` are 1..4; the coefficient 3 in the numerator is fixed. The denominator c_2^2 - c_3^2 c_1 is never zero.
ANSWER TESTS: The key `ta` is the expanded numerator over c_2^2 - c_3^2 c_1, as Maxima's `ratsimp` and simplification give it, compared with EqualComAss, so only that shape (up to order) is accepted. Mark 1 or 0; penalty 0.1.
FEEDBACK: No mistakes are recognised. The worked solution multiplies by the conjugate and shows the result.
KEYWORDS: surds; conjugates; expanding surd brackets; difference of two squares; rationalising denominators, rationalise, rationalize, denominator, surd, conjugate, square root

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
