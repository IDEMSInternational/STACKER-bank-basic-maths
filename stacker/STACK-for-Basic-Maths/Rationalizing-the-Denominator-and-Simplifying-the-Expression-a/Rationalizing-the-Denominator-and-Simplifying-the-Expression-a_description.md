GOAL: Rationalise a fraction with an integer and a square root on top and a sum of roots below, then simplify it fully.
DESCRIPTION: The student sees (a + sqrt(a))/(sqrt(4a) + sqrt(a)), for example (3+sqrt(3))/(2*sqrt(3)+sqrt(3)), is told to rationalise the denominator and give the answer as a fully simplified fraction, and types it in one algebraic box.
STRUCTURE: One part, one box, marked by `prt1`.
RANDOMIZATION: `aa` is an integer from 1 to 6, not 4 (so 1, 2, 3, 5 or 6); everything else is built from it.
ANSWER TESTS: The key `ta` is the numerator times the conjugate `cc`-`dd` (which is just sqrt(`aa`)), expanded, over the rationalised denominator 3*`aa`, for example (3*sqrt(3)+3)/9. Node 0 compares with EqualComAss, so only that exact form, up to order, gets full marks.
FEEDBACK: Node 1 checks whether the answer is equal in value to the original fraction `expr1` (no test is named, so the default algebraic equivalence) and gives 0.25 with the message that the answer "seems to represent the initial expression". Any other answer gets 0. The general feedback shows the conjugate multiplication and the key.
KEYWORDS: surds; simplifying square roots; conjugates; rationalising denominators; cancelling fractions, rationalise, rationalize, denominator, surd, simplify, square root, fraction

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
