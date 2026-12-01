GOAL: The student uses the laws of indices to write a quotient of numeric powers as var1^n·var2^m.
DESCRIPTION: The student writes an expression such as (27^3·16^2·6)/(3^(−4)·2^9) in the form 3^n·2^m with integers n, m. The numerators are powers of the bases written as numbers. There is one algebraic box.
STRUCTURE: One part with one box and one tree, `prt1`.
RANDOMIZATION: `var1` is 3 or 5 and `var2` is 2 or 4. `aa`, `bb`, `cc`, `dd` and `ee` are 2..4, and `ff` is 8..10. The expression is (var1^aa)^cc·(var2^bb)^dd·(var1·var2)/(var1^(−ee)·var2^ff). Its answer has n = aa·cc + 1 + ee and m = bb·dd + 1 − ff, and m can be negative, zero or one.
ANSWER TESTS: The answer `ta1` = var1^pwr1·var2^pwr2. Simplification is off, and the answer must match exactly up to order (EqualComAss). An evaluated number or any other arrangement fails.
FEEDBACK: The right form scores 1 and anything else 0, with no mistake feedback. The worked solution rewrites each number as a power of its base, applies the power-of-a-power rule and collects the exponents. The penalty is 0.1.
KEYWORDS: laws of indices; power of a power; negative exponents; multiplying and dividing powers with the same base, indices, exponents, laws of indices, simplify powers, negative exponent, index form

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
