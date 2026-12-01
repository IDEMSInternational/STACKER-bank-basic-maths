GOAL: Write a power times a product of the primes 2, 3 and 5 as a product of prime powers.
DESCRIPTION: The student is given A = p^n × q × r^m, with p, q and r being 2, 3 and 5 in a random order, and is asked to write kA as a product of prime powers, where k is a number such as 3^5 or 4^2. One algebraic box.
STRUCTURE: One part, one tree `prt1`.
RANDOMIZATION: `primelist` is a shuffle of [2,3,5], `pwr` is one of 2, 3 or 5, and `var_1` is an integer from 2 to 5. The multiplier `coeff` = `var_1`^`pwr`. The exponents `n` and `m` are never given values, so they stay as letters.
ANSWER TESTS: The model answer is `ta` = factor(factor(`coeff`)·`AA`), for example 2^n·3^6·5^m. Node 0 accepts it in that exact form, with the factors in any order (EqualComAss, simplification off).
FEEDBACK: A wrong answer gets "does not contain prime factors of kA". If node 3's lowest-terms test fails, the student also gets "can be simplified further". Every route then ends at a node that shows the worked factorisation and leaves the score unchanged. An answer that is equal in value but not factorised gets 0, usually with no specific message.
KEYWORDS: prime factorisation, powers, multiplying powers with the same base, prime factors, prime factorisation, powers, indices, product of primes, factor

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
