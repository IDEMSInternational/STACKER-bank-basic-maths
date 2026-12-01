GOAL: The student solves ln(x - a) - ln(x) = b using the quotient law and exponentiation, and gives x exactly in terms of e.
DESCRIPTION: The student solves an equation such as ln(x+3) - ln(x) = 5 and enters x exactly, using %e for e, in one box.
STRUCTURE: One part, one box, one tree (`prt1`).
RANDOMIZATION: `aa` is ±(1 to 8); `bb` is an integer from -8 to 8, not 0, ±1 or `aa`. The signs of `aa` and `bb` are independent.
ANSWER TESTS: The key is aa/(1 - e^bb), checked with AlgEquiv (any equivalent exact form).
FEEDBACK: Right or wrong only. Penalty 0.1. The worked solution combines the logs, exponentiates and solves the linear equation.
KEYWORDS: quotient law of logarithms; exponentiating both sides to remove ln; solving a linear equation for x; entering e as %e, logarithmic equation, natural logarithm, ln, laws of logarithms, exponential, exact answer, e, solve for x

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
