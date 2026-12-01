GOAL: The student finds the inverse of a 2×2 matrix with the determinant formula.
DESCRIPTION: The student is given a 2×2 integer matrix A and enters A^-1 in a 2×2 matrix box. The entries are fractions.
STRUCTURE: A single part with one matrix input and one tree.
RANDOMIZATION: `k` is drawn from 2 to 4 and `n` from 1 to 3. A = [[2k, k], [2n+1, n+1]], chosen so that det A = k.
ANSWER TESTS: invert(A), any equivalent form.
FEEDBACK: Entering the transpose of A scores 0, with the note that the transpose is generally not the inverse. The worked solution gives the general swap-and-negate formula, the determinant k and the resulting matrix.
KEYWORDS: determinant of a 2x2 matrix; inverse of a 2x2 matrix; adjugate; multiplying a matrix by a scalar, inverse matrix, 2x2 matrix, determinant, adjugate, matrix inversion

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
