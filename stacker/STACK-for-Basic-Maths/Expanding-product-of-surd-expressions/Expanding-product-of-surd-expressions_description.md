GOAL: The student expands a product of two binomials whose terms are multiples of the same square root, some written with the factor under the root, and simplifies it to an integer.
DESCRIPTION: The student expands and simplifies a product such as (sqrt(75) − 2·sqrt(3))(4·sqrt(3) + sqrt(48)). In each bracket, one term has its coefficient absorbed under the root. All terms are multiples of sqrt(root), so the result is a whole number. There is one algebraic box.
STRUCTURE: One part with one box and one tree, `prt1`.
RANDOMIZATION: `root` is one of 2, 3, 5, 6, 7, 10. `sgn1` and `sgn2` are ±1. `coeff1` and `coeff3` are 2..9, `coeff2` ≠ `coeff1` and `coeff4` ≠ `coeff3`. `absorb_coeff` picks which term in each bracket is written under the root (first or second).
ANSWER TESTS: The answer `ta1` = (coeff1 + sgn1·coeff2)(coeff3 + sgn2·coeff4)·root, an integer that is never zero. It must match exactly, up to order (EqualComAss).
FEEDBACK: An exact match scores 1. An equivalent but unsimplified answer, e.g. a product of numbers, scores 0 with a message to collect like surds. Wrong answers score 0 with no message. The worked solution expands the four products and then shows a second method: rewrite every term as a multiple of sqrt(root) and multiply the two bracket sums. The penalty is 0.1.
KEYWORDS: surds; simplifying square roots; multiplying surds; expanding brackets; collecting like surds, surds, square roots, expand, simplify, multiply brackets, like surds, radicals

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
