GOAL: The student factorises a quadratic equation into two linear factors and gives its solution set.
DESCRIPTION: An expanded quadratic equation such as 6x^2 + 7x - 3 = 0 is shown. The student types the quadratic in factored form in one algebraic box (shown before "= 0"), then the solutions as a set, for example {x1, x2}, in a second box.
STRUCTURE: Two parts shown together, each with its own tree (`fac` for the factored form, `prt1` for the set); they are marked independently.
RANDOMIZATION: The letter `v` is one of x, y, z, t; `cf1` and `cf2` are integers 1..5; `a` is an integer -5..5 (it can be 0); `b` is ±1..6. The equation is the expansion of (cf1 v + a)(cf2 v + b).
ANSWER TESTS: Factored form: `factor(sol)`, compared with EqualComAss, so the factors must match Maxima's factorisation up to order. Solution set: {-a/cf1, -b/cf2}, compared with the Sets test (order does not matter), fractions in lowest terms. Mark 1 or 0 per part; penalty 0.1.
FEEDBACK: No mistakes are recognised. The worked solution describes splitting the middle term, shows the factorisation, sets each factor to zero and gives the solution set.
KEYWORDS: factorising quadratics; splitting the middle term; zero product rule; set notation, quadratic equation, factorise, factorisation, roots, solution set, zero product

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
