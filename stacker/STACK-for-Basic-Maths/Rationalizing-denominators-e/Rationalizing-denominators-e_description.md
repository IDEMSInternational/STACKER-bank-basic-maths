GOAL: The student removes the square root from the numerator of (e_1 + √x)/x by multiplying by the conjugate.
DESCRIPTION: "Rationalize (the denominator or numerator where possible)" (e_1 + √x)/x, for example (2 + √x)/x; the student types the result into one algebraic box.
STRUCTURE: A single part with one tree (`prt1`).
RANDOMIZATION: `e_1` is 1..4.
ANSWER TESTS: The key `ta` is (e_1^2 - x)/(e_1 x - x^(3/2)), the numerator and denominator each run through `ratsimp`, compared with EqualComAss, so only that shape (up to order) is accepted. Mark 1 or 0; penalty 0.1.
FEEDBACK: No mistakes are recognised. The worked solution multiplies top and bottom by e_1 - √x and gives the result.
KEYWORDS: algebraic surds; conjugates; difference of two squares; rationalising a numerator, rationalise, rationalize, numerator, surd, conjugate, square root, algebraic

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
