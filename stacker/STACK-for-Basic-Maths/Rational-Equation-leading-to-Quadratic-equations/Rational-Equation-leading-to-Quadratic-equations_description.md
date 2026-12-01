GOAL: The student solves an equation of algebraic fractions by clearing denominators and factorising the resulting quadratic.
DESCRIPTION: An equation (2x - d)/(x + t) = x/(x - d1) + k/(x^2 + ...) is shown; the student gives its two solutions in two algebraic boxes ("x = ... or x = ...").
STRUCTURE: A single part with two boxes marked together by one tree (`prt1`), in either order.
RANDOMIZATION: The solutions `x_1` and `x_2` are distinct integers -5..5; `x_term_add` (1..5) and `d_1` (1..4) are chosen so that neither excluded value -x_term_add nor d_1 is a solution; the other coefficients follow so the equation reduces to (x - x_1)(x - x_2) = 0.
ANSWER TESTS: The set of the two entries must equal {x_1, x_2}, so order does not matter. Both right: 1; exactly one right value among the entries: 0.5; penalty 0.1.
FEEDBACK: With one right value: "One of your values of x is incorrect". The worked solution factorises the denominators, multiplies by their LCM, expands, factorises and states the two solutions.
KEYWORDS: algebraic fractions; lowest common denominator; factorising denominators; solving quadratics by factorising; excluded values, rational equation, algebraic fractions, quadratic equation, common denominator, factorise, solve

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
