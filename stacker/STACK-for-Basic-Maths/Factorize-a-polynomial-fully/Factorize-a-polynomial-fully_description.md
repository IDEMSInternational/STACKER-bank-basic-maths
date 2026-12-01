GOAL: The student fully factorises a quartic that is the product of four distinct linear factors, two of which form a difference of squares.
DESCRIPTION: The student is shown an expanded monic quartic, e.g. x^4 + 3x^3 - 15x^2 - 27x + 54, and asked to factorise it fully; one algebraic box takes the product of linear factors. No factor is given.
STRUCTURE: One part, one box, one tree `prt1`.
RANDOMIZATION: The factors are x+`const1`, x-`const1`, x+`const3` and x+`const4`, with `const1` from 1..10 and `const3`, `const4` from -9..9, non-zero, distinct from each other and from ±`const1`. So the four roots are distinct.
ANSWER TESTS: Right answer `ta` = factor(`expr_expanded`), the product of the four linear factors, tested with EqualComAss: those factors in any order.
FEEDBACK: Any answer equal in value to the quartic but not in the accepted factored form, including the unchanged quartic and partly factorised forms such as (x^2-9)(x+2)(x+3), gets 0.5. Its message says the answer looks like the initial expression and suggests long division by one of the factors, which it names. Anything else gets 0 with no message. Penalty 0.1. The general feedback is a short worked solution: it divides out two factors in turn and arrives at the full factorisation, without showing the divisions.
KEYWORDS: factor theorem; polynomial division; difference of squares; factorising, factorise quartic, linear factors, polynomial division, factor theorem, degree four, fully factorised

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
