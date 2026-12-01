GOAL: The student factorises k³·a⁶ − b⁶ as a difference of cubes and then a difference of squares.
DESCRIPTION: The student factorises an expression such as 64a⁶ − b⁶ "to its simplest form". There is one algebraic box.
STRUCTURE: One part with one box and one tree, `prt1`.
RANDOMIZATION: `const_base` is 3..9, and the expression is const_base³·a⁶ − b⁶.
ANSWER TESTS: The answer `ta1` = `sol3` = (sqrt(k)·a − b)(sqrt(k)·a + b)(k²a⁴ + k·a²b² + b⁴), with k = `const_base`. It must match exactly, up to order (EqualComAss).
FEEDBACK: An exact match scores 1. Node 1 is meant to catch stopping after the difference of cubes. It scores 0.5 with "a²−b² can be simplified further to (a−b)(a+b)". But it compares by value, so every equivalent answer that is not the exact key lands there, including the question's own expression. Wrong answers score 0. The worked solution applies the difference-of-cubes formula, then splits the quadratic bracket. The penalty is 0.1.
KEYWORDS: difference of cubes; difference of squares; factorisation, factorise, difference of cubes, difference of squares, sixth powers, fully factorised

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
