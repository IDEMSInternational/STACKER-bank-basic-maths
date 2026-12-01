GOAL: The student uses one given linear factor and polynomial long division to factorise a quartic fully into linear factors.
DESCRIPTION: The student is shown an expanded monic quartic and told that x+c is one of its factors, e.g. "given that x+3 is a factor, factorise x^4 + ... fully". One algebraic box takes the product of four linear factors.
STRUCTURE: One part, one box, one tree `prt1`.
RANDOMIZATION: The factors are x+`const1` (the given one), x-`const1`, x+`const3` and x+`const4`, with `const1` from 1..10 and `const3`, `const4` from -9..9, non-zero, distinct from each other and from ±`const1`.
ANSWER TESTS: Right answer `ta` = factor(`expr_expanded`), tested with EqualComAss: the four linear factors in any order.
FEEDBACK: Any answer equal in value but not fully factorised, including the unchanged quartic, gets 0.5 and is told it looks like the initial expression and to use long division by the given factor. Anything else gets 0 with no message. Penalty 0.1. The general feedback is a worked solution: a long-division layout dividing the quartic by the given factor, term by term with each remainder down to 0, then the quotient split further into the full factorisation.
KEYWORDS: polynomial long division; factor theorem; difference of squares; factorising, factorise quartic, long division, given factor, linear factors, polynomial division

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
