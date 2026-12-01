GOAL: The student solves |a x + b| = d by splitting into the positive and negative cases, and gives both roots as a set.
DESCRIPTION: The student solves an equation such as |3x - 2| = 7 and types the solution set in curly braces into one box, with a hint on set syntax and on {} for no solutions.
STRUCTURE: One part, one box, one tree (`prt1`).
RANDOMIZATION: `aa` is one of -3, -2, 2, 3, 4, 5; `bb` is one of -3, -2, -1, 1, 2, 3, 4; `dd` = rand(8) + |`bb`| + 2, so it is always positive and there are always two distinct roots.
ANSWER TESTS: The key `ta1` = {(dd - bb)/aa, (-dd - bb)/aa}, checked with AlgEquiv, so any order and any equivalent form of the two numbers is accepted.
FEEDBACK: Right or wrong only. Penalty 0.1. The worked solution splits into the two cases and solves each.
KEYWORDS: absolute value; linear equations; splitting into positive and negative cases; set notation, absolute value equation, modulus, linear equation, two solutions, solution set

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
