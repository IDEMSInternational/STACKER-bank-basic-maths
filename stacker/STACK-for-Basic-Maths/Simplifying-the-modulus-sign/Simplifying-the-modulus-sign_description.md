GOAL: The student rewrites expressions containing absolute values without the modulus sign, using a given interval to decide the sign of each inside expression.
DESCRIPTION: Three boxes: (i) |a1 - x| for x < a1; (ii) |x| + |x + a2| for -a2 < x < 0; (iii) |x||x - a3| for 0 < x < a3. Each takes an algebraic expression in x (part (ii) simplifies to the constant a2).
STRUCTURE: Three independent parts shown together, each with its own tree (`prt1`, `prt2`, `prt3`).
RANDOMIZATION: `a1`, `a2` and `a3` are each integers from 1 to 7, drawn independently.
ANSWER TESTS: (i) a1 - x; (ii) a2 (stored as -x+x+a2); (iii) x(a3 - x). Each uses AlgEquiv, so any equivalent form is accepted.
FEEDBACK: Right or wrong only, 1 mark each. Penalty 0.1. The worked solution states the sign of each inside expression and removes the bars.
KEYWORDS: absolute value; sign of an expression on an interval; piecewise definition of modulus, absolute value, modulus, remove modulus, sign, interval, rewrite without modulus

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
