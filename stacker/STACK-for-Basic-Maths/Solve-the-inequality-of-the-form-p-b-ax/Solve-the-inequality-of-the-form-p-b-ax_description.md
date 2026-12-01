GOAL: The student solves a double linear inequality with a negative x coefficient, reversing the inequality when dividing, and gives the solution as inequalities and as an interval.
DESCRIPTION: The student solves ee ≤ bb - aa x < dd. (a) Enter the solution as inequalities in x (e.g. x > p and x <= q), with a syntax table. (b) Enter it as an interval using oc(a,b) and the other interval functions, with a second syntax table.
STRUCTURE: Two parts shown together, `prt1` for (a) and `prt2` for (b); they are marked independently.
RANDOMIZATION: `aa` is 2 to 10; `bb` is -6 to 6, not 0; `ee` is either -10 or -2, and `dd` either 1 or 10 (rand picks from a two-element list).
ANSWER TESTS: (a): AlgEquiv to x > (bb - dd)/aa and x ≤ (bb - ee)/aa. (b): AlgEquiv to the half-open interval ((bb - dd)/aa, (bb - ee)/aa] for 1, or 0.5 if it equals the intersection of the two half-lines.
FEEDBACK: A wrong (a) gets a worked solution in `prt1`. (b) offers 0.5 with a hint to combine an intersection into one interval. Penalty 0.1. The general feedback solves each side, writes each as an interval, and intersects them.
KEYWORDS: linear inequalities; double inequalities; reversing the inequality when dividing by a negative; interval notation; intersection of intervals, inequality, double inequality, linear inequality, interval notation, half-open interval, reverse sign, solve for x

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
