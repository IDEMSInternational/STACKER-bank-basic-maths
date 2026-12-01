GOAL: The student factorises an expression in a and b by treating it as a quadratic in a²b⁴.
DESCRIPTION: The student factorises fully an expression such as 6a⁴b⁸ + 7a²b⁴ − 3, which is (2a²b⁴ + 3)(3a²b⁴ − 1). There is one algebraic box.
STRUCTURE: One part with one box and one tree, `prt1`.
RANDOMIZATION: `c_11` is 2, 3 or 5 and `c_21` is 2, 3 or 5 but different from `c_11`. `c_12` and `c_22` are non-zero in −6..6 and not multiples of their leading coefficient, so each factor (c·X − d) is primitive. The quadratic (c_11·X − c_12)(c_21·X − c_22) is then expanded with X = a²b⁴.
ANSWER TESTS: The answer `ta` = factor(`expr`), the product of the two quadratic-in-X factors. It must match exactly, up to order (EqualComAss).
FEEDBACK: The right form scores 1 and anything else 0, with no mistake feedback. The worked solution splits the middle term and groups: c_21·X(c_11·X − c_12) − c_22(c_11·X − c_12).
KEYWORDS: substitution to reduce to a quadratic; factorising non-monic quadratics; grouping, factorise, hidden quadratic, quadratic in disguise, substitution, grouping, non-monic

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
