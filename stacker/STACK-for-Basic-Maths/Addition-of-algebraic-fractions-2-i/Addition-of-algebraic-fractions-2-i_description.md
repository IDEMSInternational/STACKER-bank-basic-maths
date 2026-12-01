GOAL: Subtract two fractions with linear numerators and denominators and write the result as one simplified fraction.
DESCRIPTION: The student combines and simplifies (x+a)/(x+a+2) - (x+b)/(x+a+4), for example (x+3)/(x+5) - (x+1)/(x+7), and types one algebraic expression.
STRUCTURE: One part, one tree `prt1`.
RANDOMIZATION: `var_1` (a) is an integer from 2 to 4 and `var_3` (b) an integer from 1 to 3. The denominators are x+a+2 and x+a+4.
ANSWER TESTS: The model answer `ta` is ratsimp of the difference: a linear numerator over the expanded quadratic denominator. The tree uses EqualComAss, so the answer must match that form up to the order of terms. A denominator left factored, as (x+5)(x+7), counts as wrong.
FEEDBACK: The tree gives no feedback. The worked solution writes the difference over the common denominator, expands both products, and gives the simplified result.
KEYWORDS: common denominator, expanding brackets, collecting like terms, simplifying algebraic fractions, algebraic fractions, subtraction, common denominator, simplify, rational expression

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
