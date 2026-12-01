GOAL: Solve a pair of linear equations in x and y with nonzero integer solutions, for example by elimination.
DESCRIPTION: The student sees two equations such as -3x + 5y = 17 and 4x - 2y = -12 and types x and y in two algebraic boxes.
STRUCTURE: One part with two boxes `ans1` and `ans2`, marked together by one tree `prt1`.
RANDOMIZATION: `coef_x_1` is ±(2 to 6). `coef_x_2` is 2 to 8, other than `coef_x_1`, and `coef_y_1` is also 2 to 8, other than `coef_x_1`. `coef_y_2` is ± a value from 2 to 8 other than `coef_y_1`, `coef_x_2` and coef_x_2*coef_y_1/coef_x_1. The solution `ta_x` is a nonzero integer from -4 to 4. `ta_y` is a nonzero integer from -4 to 4, different from `ta_x` and chosen so that neither right-hand side is 0.
ANSWER TESTS: Algebraic equivalence on each value. The tree first compares the set {ans1, ans2} with {ta_x, ta_y}, then checks each box.
FEEDBACK: Both right scores 1. The two values swapped between the boxes scores 0.8, with "It looks like you swapped the solutions". Otherwise each right value earns 0.5, with "Your solution for x (y) is correct / not correct". Penalty 0.1. The worked solution eliminates y by multiplying the equations by lcm factors, adds or subtracts them, solves for x and substitutes back into (1).
KEYWORDS: simultaneous linear equations; elimination method; substitution back to find the second unknown, simultaneous equations, linear system, elimination, substitution, two unknowns, solve for x and y

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
