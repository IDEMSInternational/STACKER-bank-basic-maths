GOAL: Apply the quadratic formula to a quadratic with irrational roots and give the exact solutions as a set.
DESCRIPTION: The student sees a v^2 + b v + c = 0, where v is a random letter, and must solve it with the quadratic formula in exact form. They type the solution set, such as {(-9+sqrt(57))/4, (-9-sqrt(57))/4}, in one algebraic box after "v ∈". A note explains curly braces, the empty set {} and sqrt().
STRUCTURE: One part, one box `ans`, one tree `prt1`.
RANDOMIZATION: `v` is one of x, y, z, t. `a` is 2 or 3, `b` is 8 to 12 and `c` is 1 to 3. The discriminant is always positive (at least 28), and in a few draws it is a perfect square: for example 3v^2+10v+3 has the rational roots -1/3 and -3.
ANSWER TESTS: `ans` against `ta` = {ta1, ta2} by algebraic equivalence, so any equivalent exact forms in either order. The input requires a set, forbids decimals and requires fractions in lowest terms.
FEEDBACK: The right set scores 1. A set with exactly one right and one wrong element scores 0.5, with feedback naming the right one and the wrong one. The set {b/(2a) ± sqrt(b^2-4ac)/(2a)} (the minus sign in front of b left out, `mistake_3`) scores 0 with a message about the formula. Penalty 0.1. The worked solution states the formula, substitutes a, b and c, and gives both roots and the solution set.
KEYWORDS: the quadratic formula; simplifying surds; writing solutions as a set, quadratic formula, exact form, surds, square root, solution set, quadratic equation

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
