GOAL: Choose which of four graphs shows the region where one linear inequality holds together with x ≥ 0 and y ≤ 0.
DESCRIPTION: The student sees the system y ≥ x_f_c x + cste_f_c, x ≥ 0, y ≤ 0 with numbers, for example y ≥ -2x + 1, x ≥ 0, y ≤ 0. Below are four JSXGraph plots, each shading the three half-planes with the common region in yellow; no yellow means the set is empty. The student picks one graph with radio buttons.
STRUCTURE: One part, one radio input `ans2`, one tree `prt2`.
RANDOMIZATION: `a` is one of -3, -2, 2, 3 and `b` one of -1, 1, 2, -2. `correct_choice` (1 to 4) sets which graph is right. The four candidate lines have (slope, intercept) (a, b), (-a, -b), (a, -b) and (-a, b). Exactly one of these, the one with positive slope and positive intercept, has an empty region.
ANSWER TESTS: Radio choice; the right option is the graph numbered `correct_choice`.
FEEDBACK: Right scores 1 and wrong scores 0, with no message. Penalty 0.1. The worked solution explains the boundary-line and test-point method, says whether the origin lies in the half-plane of the first inequality, and shows the correct plot.
KEYWORDS: linear inequalities in two variables; boundary lines and half-planes; testing the origin; intersecting regions; the fourth quadrant, linear inequalities, system of inequalities, half-plane, quadrant, feasible region, graph, shaded region, multiple choice

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
