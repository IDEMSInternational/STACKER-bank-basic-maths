GOAL: List two sets given by a rule: the multiples of n inside a range, and the distinct prime factors of a composite number.
DESCRIPTION: (a) A = {x | x is a multiple of n between n-2 and n^2}, for example multiples of 8 between 6 and 64; the student types the set. (b) B = {y | y is a prime factor of N} for a number N with three or four distinct primes, for example 60; the student types the set of primes. Two algebraic boxes.
STRUCTURE: Two independent parts shown together, marked by `prt1` and `prt2`.
RANDOMIZATION: `n` is one of 7, 8, 9, 10, 11. `composite_number` is drawn from the first 100 integers that have at least three distinct prime factors (`index_num` 1 to 100).
ANSWER TESTS: (a) the Sets test against n, 2n, ..., (n-1)n, so n^2 is excluded. (b) the Sets test against the distinct primes of N.
FEEDBACK: (a) The set including n^2 gets 0.5 with a note that the range excludes n^2. (b) Node 1 compares the answer with the factorisation `C` by value, giving 0.25 with praise for "identifying the prime factors". The general feedback lists the multiples with their products and gives the prime factorisation and the set of primes.
KEYWORDS: set-builder notation; multiples; prime factorisation; prime factors, set-builder notation, multiples, prime factors, prime factorisation, list elements, roster form

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
