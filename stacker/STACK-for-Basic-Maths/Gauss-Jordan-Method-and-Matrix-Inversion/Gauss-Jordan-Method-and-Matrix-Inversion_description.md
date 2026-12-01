GOAL: The student inverts a 3 by 3 integer matrix of determinant 1 by row-reducing it beside the identity matrix.
DESCRIPTION: The student is given a 3×3 integer matrix A and asked to use the Gauss-Jordan method to find A^{-1}, entering it in a 3×3 matrix input. The inverse has integer entries.
STRUCTURE: One part, one box, one tree.
RANDOMIZATION: A = U·L, where U is upper unitriangular and L lower unitriangular, with small random integer entries (U: 0..2, -2..-3 and 2..5; L: 2..3, 1 and -2..-3). So det A = 1 and the inverse is an integer matrix.
ANSWER TESTS: The student's matrix is accepted when A times it equals the identity (EqualComAss on the simplified product), so any correct inverse in any form counts.
FEEDBACK: A wrong matrix gets 0 and is shown A times their answer, which is not I. Penalty 0.1. The general feedback is a worked solution: it shows the augmented matrix [A | I] and the reduced result [I | A^{-1}], without the individual row operations.
KEYWORDS: inverse of a matrix; augmented matrix; elementary row operations; reduced row echelon form; matrix product; identity matrix, Gauss-Jordan, matrix inverse, row operations, augmented matrix, reduced row echelon form, 3x3 matrix, identity matrix, row reduction

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
