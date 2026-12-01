GOAL: The student factorises a quadratic (often non-monic) into two linear factors as the first step of solving it.
DESCRIPTION: The student is shown an expanded quadratic set equal to zero, e.g. 6x^2+11x+3 = 0, in a randomly chosen letter (x, y, z or t), and is told to solve it by factorising; the single algebraic box asks only for the quadratic in factored form (the box is followed by "= 0"). No roots are asked for.
STRUCTURE: One part, one box, one tree `fac`.
RANDOMIZATION: The variable `v` is drawn from x, y, z, t; the leading coefficients `cf1` and `cf2` from 1..5; the constant `a` from -5..5 (0 allowed) and `b` from ±1..±6. The quadratic is the expansion of (`cf1`*v+`a`)(`cf2`*v+`b`). No condition stops a common factor (e.g. `cf1`=2, `a`=4) or `a`=0.
ANSWER TESTS: Right answer `ta_1` = (`cf1`*v+`a`)*(`cf2`*v+`b`), tested with EqualComAss: the student's product must be that same pair of factors, in any order and with terms in any order inside each factor. Any other way of writing the factorisation is marked wrong.
FEEDBACK: No mistakes are recognised; a wrong answer gets 0 with no message. Penalty 0.1. The general feedback is a worked solution: it shows the factorised form, sets each factor to zero and gives the two roots and the solution set.
KEYWORDS: factorising quadratics; non-monic quadratics; solving by factorising, factorise quadratic, quadratic equation, linear factors, solve by factorising, factored form

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
