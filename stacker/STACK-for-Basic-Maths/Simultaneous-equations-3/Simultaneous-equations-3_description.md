GOAL: The student solves a triangular system of three linear equations by back-substitution.
DESCRIPTION: The student is given a1 x_1 + b1 x_2 + c1 x_3 = d1, b2 x_2 + c2 x_3 = d2 and x_3 = t, and enters x_1 and x_2 in two algebraic boxes.
STRUCTURE: Two boxes marked by one tree (`prt1`) with two nodes, half a mark each, shown together.
RANDOMIZATION: The solution values `tax1` and `tax2` are integers from -5 to 5; `tax3` is from -5 to 5, not 0. `a1`, `c1` and `c2` are from -5 to 5, not 0; `b1` is ±2 and `b2` is ±3. The right-hand sides are computed from the solution, so the answers are integers.
ANSWER TESTS: x_1 = `tax1` and x_2 = `tax2`, each by AlgEquiv (any equivalent form); 0.5 each.
FEEDBACK: No feedback text, only the half marks. Penalty 0.1. The worked solution substitutes x_3 into the second equation to get x_2, then both into the first to get x_1.
KEYWORDS: linear simultaneous equations; substitution; back-substitution; solving linear equations, simultaneous equations, linear system, three unknowns, back substitution, triangular system, substitution

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
