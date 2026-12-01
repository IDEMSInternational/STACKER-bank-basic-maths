GOAL: Add two algebraic fractions, multiply the result by a quadratic-over-quadratic fraction, and simplify fully.
DESCRIPTION: The student simplifies ((x+p)/(x^2-p^2) + e/(x+p)) · (2x^2 - s x + s+2)/((q+1)x^2 - (q+3)x) and types one algebraic expression.
STRUCTURE: One part, one tree `prt1`.
RANDOMIZATION: `var_1` (p) is an integer from 2 to 5, `expr_3` (e) from 1 to 3, `var_3` (s) from 3 to 12 and `x1` (q) from 3 to 5. They are drawn independently.
ANSWER TESTS: The model answer `ta` is ratsimp of the product, a single fraction with expanded numerator and denominator. EqualComAss requires that exact form up to the order of terms, so a correct answer with a factored denominator is marked wrong.
FEEDBACK: The tree gives no feedback. The worked solution combines the first two fractions over x^2 - p^2, then rewrites the quadratic numerator 2x^2 - s x + s+2 as (2x - q)(x - q - 2). Because `var_3` is drawn independently of `x1`, that factorisation is not equal to the numerator, so the middle lines are wrong; the final line shows the correct `ta`.
KEYWORDS: difference of two squares, common denominator, factorising quadratics, multiplying and cancelling algebraic fractions, algebraic fractions, addition, multiplication, factorise, cancel, simplify, rational expression

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
