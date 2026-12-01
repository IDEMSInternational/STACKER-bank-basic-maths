GOAL: The student spots a difference of two squares in a denominator and cancels it against a − b.
DESCRIPTION: The student simplifies (a − b) / ((a^(1/k) − b^(1/k))(a^(1/k) + b^(1/k))) and gives the result in simplest form p/q. Depending on the draw the denominator uses square roots, fourth roots, squares or fourth powers of a and b. One algebraic box.
STRUCTURE: A single part with one tree (`prt1`) of three nodes.
RANDOMIZATION: `power` is one of 2, 4, 1/4, 1/2. The answers are, in turn: 1; √a + √b; 1/((a+b)(a²+b²)(a⁴+b⁴)); 1/((a+b)(a²+b²)).
ANSWER TESTS: Node 0 checks that the numerator and denominator of the answer equal those of the key `simplify(expr)`; node 1 is meant to accept a denominator written expanded; node 2 accepts anything algebraically equivalent to the factored key `ta_1`. Each gives full marks.
FEEDBACK: No mistake is recognised and no message is shown; a non-equivalent answer scores 0. Penalty 0.1 per extra try. The worked solution quotes a² − b² = (a + b)(a − b), rewrites the denominator and gives the result.
KEYWORDS: difference of two squares; fractional exponents and roots; index laws; cancelling common factors in fractions, difference of squares, surds, fractional powers, indices, cancel, simplify fraction, rational expression

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
