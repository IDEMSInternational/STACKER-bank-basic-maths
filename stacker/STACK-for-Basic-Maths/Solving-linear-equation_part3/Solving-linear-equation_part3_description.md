GOAL: Give one point (x, y) that makes each of two linear inequalities in two variables true.
DESCRIPTION: The student sees a system of two inequalities, y ≥ -k x - h and y < -n x - m with numbers, for example y ≥ -2x + 2 and y < x + 3. For each inequality they enter a point that satisfies it in a matrix input of 2 rows and 1 column. The text does not say which cell holds x and which holds y.
STRUCTURE: Two independent parts, `ans1` with `prt1` and `ans2` with `prt2`, shown together.
RANDOMIZATION: `h` is 2 or -2. `k` is one of 1, 2, -1, 3, -3. `m` is one of -1, 1, 3, 2, -3, -2 and `n` one of 2, 1, -2, -1. `position_f` is fixed at 2, so `list_cste`, `list_var`, `choics` and `bb1` are leftovers that are never used.
ANSWER TESTS: Property checks with any point accepted. The first point must satisfy ans1[2,1] ≥ x_f·ans1[1,1] + cste_f (top cell x, bottom cell y). The second must satisfy the strict inequality ans2[2,1] < -n·ans2[1,1] - m.
FEEDBACK: A valid point scores 1. An invalid one scores 0, with the substituted inequality shown and "which is a false statement. Try again". Penalty 0.1. The worked solution gives (0, `ta1a`) and (0, -m-1) and checks each by substitution.
KEYWORDS: linear inequalities in two variables; substituting coordinates to test an inequality; strict and non-strict inequalities, linear inequality, point, coordinates, test point, half-plane, system of inequalities, example

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
