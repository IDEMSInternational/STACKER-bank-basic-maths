GOAL: Rationalise a fraction whose denominator is a square root times a difference of two square roots, using the conjugate.
DESCRIPTION: The student sees an integer over sqrt(p)*(sqrt(q)-sqrt(r)), for example 3/(sqrt(2)*(sqrt(3)-sqrt(5))), with the instruction "Rationalize (the denominator or numerator where possible)", and types the result in one algebraic box.
STRUCTURE: One part, one box, marked by `prt1`.
RANDOMIZATION: The numerator `f_1` is an integer from 1 to 4; `f_2`, `f_3`, `f_4` are three different integers from 2 to 7, never 4 (so drawn from 2, 3, 5, 6, 7).
ANSWER TESTS: The key `ta` is the fraction after multiplying top and bottom by sqrt(`f_3`)+sqrt(`f_4`): `f_1`*(sqrt(`f_3`)+sqrt(`f_4`)) over sqrt(`f_2`)*(`f_3`-`f_4`), as Maxima writes it after ratsimp. It is compared with EqualComAss, so only that form, up to the order of terms and factors, is accepted.
FEEDBACK: None beyond right or wrong. The general feedback shows the conjugate step and the key.
KEYWORDS: surds; conjugates; difference of two squares; simplifying surd products; rationalising denominators, rationalise, rationalize, denominator, surd, conjugate, square root

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
