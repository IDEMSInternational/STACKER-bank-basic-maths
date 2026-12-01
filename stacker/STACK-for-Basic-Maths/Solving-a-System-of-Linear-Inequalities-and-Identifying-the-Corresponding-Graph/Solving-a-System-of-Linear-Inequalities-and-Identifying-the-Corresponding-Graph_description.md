GOAL: Pick, from four plotted regions, the one where two linear inequalities in x and y both hold.
DESCRIPTION: The student sees a system of two inequalities, y ≥ x_f x + cste_f and y < -n x - m, with numbers, for example y ≥ 2x - 1 and y < x + 2. Below it are four JSXGraph plots, Graph 1 to Graph 4. Each plot shades two half-planes and their overlap in yellow, and a note says an empty solution set shows no yellow. The student picks one graph with radio buttons.
STRUCTURE: One part, one radio input `ans5`, one tree `prt5`.
RANDOMIZATION: `h` is 1 to 3 and `k` is one of 1, 2, -1, 3, -3. `m` is one of -1, -3, -2 and `n` one of 2, 1, -2, -1. `position_f` (1 to 4) sets which graph is right. The four candidate first boundaries have (slope, intercept) (k, -h), (-k, -h), (k, -h+1) and (-k, -h-1). The second boundary is the same in all four plots, so the decoys differ only in the first line.
ANSWER TESTS: Radio choice; the right option is the graph numbered `position_f`.
FEEDBACK: Right scores 1 and wrong scores 0, with no message. Penalty 0.1. The worked solution explains the method in general (draw the boundary line, test a point such as the origin, keep the half-plane where it holds) and shows the correct plot. It does not carry out the test on the given inequalities.
KEYWORDS: linear inequalities in two variables; boundary lines and half-planes; testing a point such as the origin; intersection of regions, linear inequalities, system of inequalities, half-plane, feasible region, graph, shaded region, multiple choice

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
