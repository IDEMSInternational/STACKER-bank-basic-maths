GOAL: The student fully factorises a monic cubic with three distinct integer roots into linear factors.
DESCRIPTION: The student is given f(x) as an expanded monic cubic, e.g. x³ − 2x² − 5x + 6, and factorises it fully. There is one algebraic box.
STRUCTURE: One part with one box and one tree, `prt5`. The worked solution has parts (a)–(e), which suggests it comes from a longer multi-part version, but only the final factorisation is asked.
RANDOMIZATION: The three roots are `pm1`·`aa`, `pm2`·`bb` and `pm3`·`cc`. `aa`, `bb` and `cc` are distinct values in 1..5, and each sign is drawn ±1.
ANSWER TESTS: The answer `ta5` = (x − r1)(x − r2)(x − r3). It must match exactly, up to order (EqualComAss).
FEEDBACK: An exact match scores 1. An equivalent but not fully factorised answer scores 0, with "not fully factorised". A non-equivalent answer scores 0 and is shown its own expansion, to compare with f(x). The worked solution lists the factor pairs of the constant term, finds a root by testing, applies the factor theorem, extracts the linear factor term by term and factorises the remaining quadratic. The penalty is 0.1.
KEYWORDS: factor theorem; testing divisors of the constant term; polynomial division; factorising quadratics, factorise cubic, factor theorem, integer roots, linear factors, polynomial division

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
