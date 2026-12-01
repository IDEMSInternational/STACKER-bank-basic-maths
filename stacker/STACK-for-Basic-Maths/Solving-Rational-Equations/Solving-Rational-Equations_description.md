GOAL: Solve a rational equation with denominators x and x^2 by combining the fractions and clearing the denominators.
DESCRIPTION: The student sees an equation of the form aa/x^2 = bb/x - cc/x^2 with numbers, for example "3/x^2 = 4/x - 2/x^2", and types the value of x in one algebraic box after "x =". Decimals are forbidden, so a fractional answer must be typed as a fraction.
STRUCTURE: One part, one box `ans1`, one tree `prt1`.
RANDOMIZATION: `aa` is an integer 1 to 5, `bb` 2 to 5, `cc` an integer from -5 to 5 other than `aa`, `bb` and 0. The solution is x = (`aa`+`cc`)/`bb`, often a fraction.
ANSWER TESTS: `ans1` against `ta_2` = (aa+cc)/bb by algebraic equivalence: any equivalent form of the number.
FEEDBACK: The right answer scores 1. Otherwise node 1 checks for the sign slip of adding cc/x^2 instead of subtracting it (x = (aa-cc)/bb, `mistake_1`): 0 marks and a hint to check the signs between the fractions. Anything else scores 0 with no comment. Penalty 0.1. The worked solution combines the right-hand side into (bb x - cc)/x^2, equates the numerators and gives x.
KEYWORDS: combining algebraic fractions over a common denominator; clearing denominators; solving a linear equation, rational equation, algebraic fractions, common denominator, cross multiply, solve for x

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
