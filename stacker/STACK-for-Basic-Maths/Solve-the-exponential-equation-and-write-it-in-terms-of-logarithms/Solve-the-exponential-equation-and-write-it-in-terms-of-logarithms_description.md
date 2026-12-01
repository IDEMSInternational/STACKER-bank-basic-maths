GOAL: The student solves an exponential equation with two different bases by taking logs to the first base, applying the power rule and isolating x in terms of a logarithm.
DESCRIPTION: The student is given base1^(x+cc) = base2^(2x+dd) and works in five steps, entering an equation (or, at the end, an expression) in each box using lg(b,a) for log base a of b: (a) x + cc = log_base1(base2^(2x+dd)); (b) the power rule applied and the bracket expanded; (c) the x terms on the left; (d) x factored out; (e) x as a quotient.
STRUCTURE: Five parts shown together, each with its own tree (`prt1` to `prt5`). Each is compared with the model answer for that step, with no follow-through from earlier answers.
RANDOMIZATION: `base1` is 2 to 6; `base2` is 2 to 8, not `base1` or its square or cube; `cc` and `dd` are 2 to 6.
ANSWER TESTS: Each step is checked with EqualComAss against the key's form for 1. An answer equivalent by AlgEquiv but in another form scores 0, or 0.5 in (e). The final answer is (dd·log_base1(base2) - cc)/(1 - 2·log_base1(base2)).
FEEDBACK: "Equal to the equation given but not in the correct form" for equivalent answers. Penalty 0.1. The worked solution walks through all five steps (the label (d) is missing).
KEYWORDS: logarithms; change of form between exponents and logs; power rule for logs; linear equations; factorising out x, exponential equation, logarithms, take logs, power rule, log base, different bases, solve for x

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
