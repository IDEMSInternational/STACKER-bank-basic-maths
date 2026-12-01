GOAL: Write a power-of-a-prime multiple of A = p^n*q*r^m as a product of prime powers, combining exponents of the same base.
DESCRIPTION: The student sees A = 2^n*3*5^m (the primes 2, 3, 5 in a random order, with letters n and m as exponents) and is asked to write k*A as a product of powers of its prime factors, where k is a number such as 16 or 243; for example 16A = 2^(n+4)*3*5^m. One algebraic box.
STRUCTURE: One part, one box, marked by `prt1`.
RANDOMIZATION: `primelist` is a random order of 2, 3, 5; `coeff` is `var_1`^`pwr` with `var_1` an integer from 2 to 5 and `pwr` one of 2, 3, 5.
ANSWER TESTS: The key `ta` is factor(factor(`coeff`)*`AA`), for example 2^(n+4)*3*5^m. Node 0 uses EqualComAss with simplification off, so the powers of the same prime must already be combined; factors may come in any order.
FEEDBACK: A right answer scores 1. Otherwise, a value-wrong answer gets "Your solution is not correct. It does not contain prime factors"; an answer that LowestTerms rejects gets "can be simplified further". Every route then ends at node 1, an always-true step that shows a worked solution (k*A written out, k factored, the result), so the worked solution appears after every attempt, right or wrong. There is no general feedback.
KEYWORDS: prime factorisation; index notation; multiplying powers with the same base, prime factors, prime factorisation, powers, index form, product of primes

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
