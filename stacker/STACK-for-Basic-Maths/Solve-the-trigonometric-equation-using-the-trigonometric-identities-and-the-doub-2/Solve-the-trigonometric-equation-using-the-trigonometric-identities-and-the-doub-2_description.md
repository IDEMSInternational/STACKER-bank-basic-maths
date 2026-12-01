GOAL: The student finds all four solutions in degrees of a·f(x)^2 + b·sin(2x) = 0 on [0, 360), using the double angle formula without step-by-step prompts.
DESCRIPTION: The student solves an equation such as 7 sin^2(x) + 3 sin(2x) = 0 for 0 ≤ x < 360 and enters four distinct solutions, to 2 decimal places where needed, in four boxes.
STRUCTURE: One part, four boxes, one tree (`prt6`).
RANDOMIZATION: `aa` is 5 to 16 and `bb` is 2 to 11, redrawn until gcd(aa, 2bb) = 1. `fx1` is sin(x) or cos(x) with equal chance.
ANSWER TESTS: The set of four answers is compared with {0, 180 or 90, 270, and the two tan solutions rounded to 2 dp} by the Sets test, in any order, for 1. Two or three correct score 0.5.
FEEDBACK: With partial success, the feedback lists the correct and the incorrect answers. Nodes 2 and 3 test the variant, not the answer, and give 0 with no message. Penalty 0.1. The worked solution applies the identity, factorises, solves f(x) = 0 from the graph, and gets tan(x) = a with the period 180.
KEYWORDS: double angle identity for sine; factorising out a common factor; zero product property; tan as sin over cos; period of tan; solutions on 0 to 360 degrees; rounding to two decimals, trigonometric equation, double angle formula, sin(2x), factorise, tan, degrees, four solutions, decimal places

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
