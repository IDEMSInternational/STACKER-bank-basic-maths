GOAL: Solve a pair of linear equations in x and y and give the solution as a column vector.
DESCRIPTION: Two equations such as 2x+3y = 11 and 3x+2y = 9 are shown. The student fills a 2×1 matrix box for (x, y).
STRUCTURE: One part, one matrix input `ans`, one tree `prt1`.
RANDOMIZATION: The coefficient matrix `A` has top-left entry 2, top-right 2 or 3, bottom-left 2 to 4 and bottom-right 2 to 5, redrawn until its determinant is nonzero. The solution `ta` has x and y each from 1 to 3.
ANSWER TESTS: The answer is the column (x; y) = `ta`, and any equivalent numbers count as right.
FEEDBACK: The tree gives right or wrong only. The worked solution solves by elimination in one of three cases: equal x coefficients, equal y coefficients, or neither (multiply and subtract to eliminate x).
KEYWORDS: simultaneous linear equations, elimination, substitution, column vector notation, simultaneous equations, linear system, elimination, solve, matrix, vector

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
