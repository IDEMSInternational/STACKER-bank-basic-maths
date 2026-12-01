GOAL: The student expands (1 - a x)^n to four terms with the binomial theorem and uses it to approximate a decimal raised to the power n.
DESCRIPTION: Part 1: expand (1 - aa x)^nn, for example (1 - 3x)^12, up to the first four terms in increasing powers of x, typed into an algebraic box before "+ ...". Part 2: substitute x = 0.001 to approximate (0.997)^12 (that is, cc^nn with cc = 1 - aa/1000), giving a decimal to five decimal places in a second box.
STRUCTURE: Two parts shown together; part 2 uses the expansion from part 1, and its tree gives follow-through credit for a value computed from the student's own part 1 answer.
RANDOMIZATION: `aa` is an integer 2..4 and `nn` an integer 8..19.
ANSWER TESTS: Part 1: 1 - nn aa x + C(nn,2) aa^2 x^2 - C(nn,3) aa^3 x^3, any algebraically equivalent form; floats are forbidden. Part 2: the four-term value at x = 0.001 rounded to 5 d.p. (`ta2`), compared algebraically as a number. Penalty 0.1.
FEEDBACK: In part 2, a value within 0.000001 of the unrounded four-term value gets 0.5 with "correct but not given to 5 decimal places"; a value equal to the student's own part 1 expansion at x = 0.001, rounded to 5 d.p., gets 0.5 with "incorrect but is consistent with your previous answers". The worked solution writes out the binomial terms with their coefficients and the substitution term by term.
KEYWORDS: binomial theorem; binomial coefficients; truncated series approximation; substitution; rounding to decimal places, binomial expansion, binomial theorem, approximation, ascending powers, decimal places, series

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
