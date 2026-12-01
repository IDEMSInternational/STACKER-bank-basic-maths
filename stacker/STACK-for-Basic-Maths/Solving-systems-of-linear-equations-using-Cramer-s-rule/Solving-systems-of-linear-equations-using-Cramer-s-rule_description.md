GOAL: Solve a two-by-two linear system with Cramer's rule, using the determinant of the coefficient matrix and the determinants with a column replaced.
DESCRIPTION: The student sees two equations in x_1 and x_2, for example 3x_1 + 5x_2 = 1 and 2x_1 + 4x_2 = 0, and is told to use Cramer's rule. They enter the solution (x_1, x_2) in a matrix input of 1 row and 2 columns.
STRUCTURE: One part, one box `ans1`, one tree `prt1`.
RANDOMIZATION: `x_1` is an integer from -5 to 5 and `x_2` another from -5 to 5, different from `x_1`. `coeff_1_1`, `coeff_2_1` and `coeff_2_2` are 1 to 8, and `coeff_1_2` is 1 to 8 but not equal to `coeff_1_1`. Nothing keeps the determinant nonzero.
ANSWER TESTS: Algebraic equivalence with matrix([x_1, x_2]).
FEEDBACK: The right answer scores 1. The two values swapped scores 0, with the message "Your answer is correct but you seem to have interchanged the values". Anything else scores 0 with no comment. Penalty 0.1. The worked solution writes the matrix form, computes D, D_1 and D_2, and gives x_i = D_i/D.
KEYWORDS: 2 by 2 determinants; Cramer's rule; matrix form of a linear system; ordered pairs, Cramer's rule, determinant, linear system, simultaneous equations, matrix, two unknowns

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
