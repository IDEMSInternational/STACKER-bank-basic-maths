GOAL: The student is meant to divide a degree-six polynomial by a quartic one by long division and give the result as quotient plus remainder over the divisor.
DESCRIPTION: The student sees (c x^6 - (c+1)x^2 + 2(c+1)x - 1) ÷ (x^4 + c x - 1) = [box] and types one algebraic expression. The intended result is c x^2 plus the remainder -c^2 x^3 - x^2 + 2(c+1)x - 1 over the divisor. One part.
STRUCTURE: One part, one input `ans1`, one tree `prt1`.
RANDOMIZATION: `coef_x6` (the c above) is an integer from 2 to 7. The other coefficients follow from it: `coef_x2` = c+1 and `coef_x` = 2(c+1).
ANSWER TESTS: The question computes the quotient `eqn_3`, the remainder `eqn_5` and the full answer `ta` = quotient + remainder/divisor, but neither the input nor the tree uses them. The input's model answer is the number 1. `prt1` compares the constant 1 with 1, so every valid answer gets full marks.
FEEDBACK: No mistakes are recognised and there is no feedback in the tree. The general feedback is a table that lays the long division out step by step with the question's values. The question note is a copy of the same table.
KEYWORDS: polynomial long division, quotient and remainder, algebraic fractions, polynomial, long division, quotient, remainder, divisor, dividend, algebraic division

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
