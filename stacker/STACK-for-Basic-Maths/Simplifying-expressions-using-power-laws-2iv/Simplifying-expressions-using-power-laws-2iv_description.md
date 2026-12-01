GOAL: The student simplifies a quotient of powers of a and b raised to a negative integer power, using the laws for quotients, powers of powers and negative exponents.
DESCRIPTION: The student sees an expression like ((a^(4-3n) b^(-5)) / (a^(6-n) b^(-8)))^(-2) and is asked to write it in the form a^m b^n, assuming non-zero bases and integer exponents. One algebraic box.
STRUCTURE: One part, one box, one tree (`prt1`).
RANDOMIZATION: `power_a` is 3 to 5; `power_b` = `power_a` - 1; `power_c` is -2 to -11; `power_d` = 2·`power_b`; `power_e` = -2·`power_a`; the outer power `power` is -2 to -4. The a exponent works out to (2 - `power_a`)(1 + n)·`power`, and the b exponent to (`power_c` + 2·`power_a`)·`power`, which can be positive, negative or zero.
ANSWER TESTS: The key `ta_1` is ratsimp of the expression, computed before `simp:false`. It is checked with EqualComAss, so the answer must match the key's structure up to order.
FEEDBACK: Right (1) or wrong (0) only. Penalty 0.1. The worked solution multiplies every exponent by the outer power and then shows the ratsimp result.
KEYWORDS: index laws; dividing powers with the same base; power of a power; negative exponents; algebraic exponents, index laws, power laws, negative exponent, power of a quotient, exponents, simplify powers

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
