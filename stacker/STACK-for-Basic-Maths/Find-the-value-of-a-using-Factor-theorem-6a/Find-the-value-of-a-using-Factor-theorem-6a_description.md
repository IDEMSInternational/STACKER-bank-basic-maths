GOAL: The student uses the factor theorem to find the unknown coefficient that makes a given linear expression a factor of a polynomial.
DESCRIPTION: The student is told x - c (with c negative, so shown as e.g. x + 2) is a factor of a polynomial such as 3x^4 + ax^3 - x^2 + 7, and must find a; one algebraic box. The answer may be a fraction.
STRUCTURE: One part, one box, one tree.
RANDOMIZATION: Three consecutive powers `power1`..`power3` with `power1` from 1..4; `coef_x` from 2..8; `const` from 2..15 (avoiding a few small values); the root `c` from -9..-1. a is whatever solves p(c) = 0, so it can be a negative or a fraction.
ANSWER TESTS: Right answer `ta`, the solution of p(c) = 0 for a; any equivalent form.
FEEDBACK: No mistakes are recognised; wrong answers get 0 with no message. Penalty 0.1. The general feedback is a worked solution: substitute x = c, simplify, and solve for a.
KEYWORDS: factor theorem; substituting into polynomials; powers of negative numbers; solving linear equations, factor theorem, unknown coefficient, polynomial, linear factor, find a

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
