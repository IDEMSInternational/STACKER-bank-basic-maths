GOAL: The student divides one monomial in x and y by another, with exponents that are multiples of m and n, using the index law for dividing powers and cancelling the numerical coefficient.
DESCRIPTION: The student sees a quotient such as (27 x^(3m) y^(8n)) / (-45 x^(5m) y^(4n)), told that all bases are non-zero reals and all exponents integers, and types the simplified expression into one algebraic box.
STRUCTURE: One part, one box, one tree (`prt1`).
RANDOMIZATION: The numerator coefficient `var_a` is a multiple of 9 from 9 to 63; the denominator coefficient `var_b` is minus a multiple of 9 from 9 to 117. The x exponent in the numerator is `power_a1`·m with `power_a1` from 2 to 4, and in the denominator (`power_a1`+2)·m, so the x part always ends up as x^(-2m). The y exponent in the numerator is `power_a2`·n with `power_a2` even from 4 to 16, and in the denominator half of that, so y keeps a positive exponent.
ANSWER TESTS: The key `ta_1` is the quotient simplified by Maxima before `simp:false` is switched on: a reduced negative fraction times y^(k n) over x^(2m). It is checked with EqualComAss, so the answer must have the key's structure, up to order of terms and factors only.
FEEDBACK: Only right (1) or wrong (0), with no specific mistakes recognised. Penalty 0.1. The worked solution shows the coefficient reduced and the exponents subtracted, then the final form.
KEYWORDS: index laws; dividing powers with the same base; simplifying numerical fractions; negative coefficients, index laws, power laws, divide powers, exponents, monomials, simplify quotient, algebraic exponent

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
