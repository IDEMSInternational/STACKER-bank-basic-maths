GOAL: The student uses the remainder theorem to find the unknown x^2 coefficient of a cubic from a given remainder.
DESCRIPTION: The student is told f(x) = x^3 + px^2 + bx + c, e.g. x^3 + px^2 - 7x + 6, leaves remainder R when divided by x - t, and must find p; one algebraic box.
STRUCTURE: One part, one box, one tree.
RANDOMIZATION: The cubic comes from three integer roots ±1..±5 (`aa`, `bb` distinct, `cc` free, random signs). The divisor's value `testval` is from -6..6, not 0 and not a root, so the remainder is non-zero. p is the cubic's actual x^2 coefficient `c2`.
ANSWER TESTS: Right answer `ta` = `c2`, an integer; any equivalent form.
FEEDBACK: No mistakes are recognised; wrong answers get 0. Penalty 0.1. The general feedback is a worked solution: f(t) = R, substitution, collecting the p-term and solving.
KEYWORDS: remainder theorem; substituting into polynomials; solving linear equations, remainder theorem, unknown coefficient, cubic, polynomial division, find p

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
