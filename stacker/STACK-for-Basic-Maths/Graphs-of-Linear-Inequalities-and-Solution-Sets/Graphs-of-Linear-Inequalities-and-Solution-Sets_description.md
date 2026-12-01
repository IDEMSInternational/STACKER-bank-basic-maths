GOAL: The student picks the graph whose shaded region is the solution set of the double inequalities aa ≤ x ≤ bb and aa ≤ y ≤ bb.
DESCRIPTION: The student is shown the system aa ≤ x ≤ bb, aa ≤ y ≤ bb and four JSXGraph plots, Graph 1 to Graph 4. Each plot highlights a square region in yellow. The student chooses the matching graph from radio buttons numbered 1 to 4.
STRUCTURE: A single part with one radio input and one tree.
RANDOMIZATION: `a` is drawn from 0 to 2 and `coef` from {2, 3, 4}, with b = a + coef. The four squares are [a, b], [a+1, b+1], [a, b+1] and [a-1, b] on both axes. `position_f` (1 to 4) picks which one is the system, which sets `aa` and `bb`. The distractors differ from the answer by one unit at an edge.
ANSWER TESTS: Only the radio option for Graph `position_f` is right.
FEEDBACK: A wrong choice gets "Check the worked solution". The worked solution draws the four boundary lines x = aa, x = bb, y = aa and y = bb, shades the region they bound and names the right graph.
KEYWORDS: linear inequalities in two variables; double inequalities; vertical and horizontal boundary lines; solution set as the overlap of half-planes, linear inequalities, system of inequalities, solution set, shaded region, half-plane, graph, square region, JSXGraph

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
