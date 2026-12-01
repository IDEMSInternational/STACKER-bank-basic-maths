GOAL: Combine a fraction over a squared linear factor with one over that factor into one simplified fraction.
DESCRIPTION: The student simplifies (3a^2 - v)/(a - k)^2 - a/(a - k), with k = v - 1 and the first denominator shown expanded, and types one algebraic expression in a.
STRUCTURE: One part, one tree `prt1` with three nodes.
RANDOMIZATION: `var_1` (v) is an integer from 2 to 6, and `var_2` = v - 1 is the root of the repeated factor.
ANSWER TESTS: Node 0 gives full marks when the student's numerator and denominator are exactly those of ratsimp(`expr`), the form with an expanded denominator. Node 1 gives full marks when the numerator matches that of `ta_1`, the combined fraction over the lowest common denominator, and the flag `is_denom` holds; this appears to be meant for the form with the denominator kept as the common denominator. Both are exact structural matches, not equivalence tests.
FEEDBACK: The tree gives no feedback text. Node 2 ("answer not fully simplified") compares the answer with the original expression but changes neither the score nor the feedback. The worked solution finds the common denominator, rewrites the second fraction over it, combines them, and gives both forms of the result.
KEYWORDS: lowest common denominator, repeated linear factors, subtracting algebraic fractions, simplifying, algebraic fractions, subtraction, common denominator, repeated factor, simplify, rational expression

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
