GOAL: The student uses the power-of-a-power and same-base product rules to reduce a product of two powered powers with algebraic exponents to a single power.
DESCRIPTION: The student simplifies (a^(k−n))^k · (a^(k+1−n))^(k+1), for example (a^(2−n))²·(a^(3−n))³ = a^(13−5n), and gives it as a^m with m an expression in n. One algebraic box.
STRUCTURE: A single part with one tree (`prt1`).
RANDOMIZATION: `power_a` from 2 to 4; `power_b` = `power_a` + 1.
ANSWER TESTS: a^(k² + (k+1)² − (2k+1)n), taken as `ratsimp` of the product, by the strict form test (up to order).
FEEDBACK: No mistake is recognised; anything else scores 0 without a message. Penalty 0.1 per extra try. The worked solution multiplies out each exponent, adds them and gives the result.
KEYWORDS: index laws; power of a power; multiplying powers with the same base; expanding and collecting linear exponents, index laws, power laws, exponents, power of a power, same base, simplify powers, algebraic exponent

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
