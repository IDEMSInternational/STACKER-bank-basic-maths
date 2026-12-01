GOAL: The student splits a constant over a product of two distinct linear factors into partial fractions.
DESCRIPTION: The student decomposes a1/((x - a1)(x + a3)) into partial fractions, for example 3/((x-3)(x+5)), typing the sum of the two fractions into one algebraic box.
STRUCTURE: A single part with one box and one tree (`prt1`).
RANDOMIZATION: `a1` is an integer 1..7 and the first factor is x - `a1` (the numerator equals that root, `a2` is the same as `a1`); `a3` is an integer 1..7 different from `a1`.
ANSWER TESTS: The answer `ta` is A/(x - a1) + B/(x + a3) with A = a1/(a1 + a3) and B = -a1/(a1 + a3), always a non-integer fraction. It is compared with EqualComAss, so the student's sum must have the key's form up to the order of terms and factors. Mark 1 or 0; penalty 0.1.
FEEDBACK: No mistakes are recognised. The worked solution writes A/(x - a1) + B/(x + a3), the cover-up identity a1 = A(x + a3) + B(x - a1), substitutes x = a1 and x = -a3 to find A and B, and states the result.
KEYWORDS: partial fractions; distinct linear factors; substituting roots to find coefficients; solving linear equations, partial fractions, decomposition, linear factors, rational function, algebraic fractions

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
