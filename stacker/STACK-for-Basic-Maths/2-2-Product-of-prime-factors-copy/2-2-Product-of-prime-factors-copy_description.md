GOAL: Write a power times a product of the primes 2, 3, 5 and 7 as a product of prime powers.
DESCRIPTION: The student is given A = p^n × q × r^m × s^k, with p, q, r and s being 2, 3, 5 and 7 in a random order, and is asked to write cA as a product of prime powers, where c is a number such as 5^7. One algebraic box.
STRUCTURE: One part, one tree `prt1`. It is a copy of the three-prime version with a fourth prime added.
RANDOMIZATION: `primelist` is a shuffle of [2,3,5,7], `pwr` is one of 2, 3, 5 or 7, and `var_1` is an integer from 2 to 5; `coeff` = `var_1`^`pwr`. The exponents `n`, `m` and `k` are never defined.
ANSWER TESTS: The model answer is `ta` = factor(factor(`coeff`)·`AA`). Node 0 accepts it in that exact form, with the factors in any order (EqualComAss).
FEEDBACK: The same as the three-prime version: "does not contain prime factors" for a wrong answer, possibly "can be simplified further", then a worked factorisation that leaves the score unchanged. That worked solution lists only three of the four primes (it leaves out `primelist[4]^k`), so its middle lines do not match the product asked for.
KEYWORDS: prime factorisation, powers, multiplying powers with the same base, prime factors, prime factorisation, powers, indices, product of primes, factor

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
