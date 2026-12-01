GOAL: The student computes the determinant of a 2 by 2 matrix.
DESCRIPTION: The student is shown a 2 by 2 matrix A and types its determinant in one numerical box.
STRUCTURE: One part, one tree (`prt1`).
RANDOMIZATION: `M` is rand(matrix([3,4],[2,5])), which appears to draw each entry separately from 0 up to one less than the listed number (0..2, 0..3, 0..1, 0..4). Nothing stops a matrix of all zeros or another trivial case.
ANSWER TESTS: determinant(`M`) by algebraic equivalence; decimals are refused.
FEEDBACK: A wrong answer gets "try again"; no worked solution; penalty 0.1.
KEYWORDS: matrices; determinant of a 2 by 2 matrix, determinant, matrix, 2x2, linear algebra

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
