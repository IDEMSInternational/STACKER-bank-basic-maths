GOAL: The student rationalises a fraction whose denominator is the sum of two square roots of linear expressions in x.
DESCRIPTION: "Rationalize" √(x + d_1)/(√(x + d_1) + √(x - d_1)), for example √(x+2)/(√(x+2) + √(x-2)); the student types the result into one algebraic box.
STRUCTURE: A single part with one tree (`prt1`).
RANDOMIZATION: `d_1` is 1..4.
ANSWER TESTS: The key `ta` is `ratsimp` of (x + d_1 - √(x^2 - d_1^2))/(2 d_1), compared with EqualComAss, so only Maxima's form (up to order) is accepted. Mark 1 or 0; penalty 0.1.
FEEDBACK: No mistakes are recognised. The worked solution multiplies by the conjugate √(x+d_1) - √(x-d_1) and gives the result.
KEYWORDS: algebraic surds; conjugates; difference of two squares; rationalising denominators, rationalise, rationalize, denominator, surd, conjugate, square root, algebraic

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
