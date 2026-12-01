GOAL: The student fully factorises a monic quadratic with two distinct integer roots.
DESCRIPTION: The student is given f(x) as an expanded monic quadratic, e.g. f(x) = x^2 - x - 6, and asked to factorise it fully; one algebraic box takes f(x) as a product, e.g. (x-3)(x+2).
STRUCTURE: One part, one box `ans5`, one tree `prt5`.
RANDOMIZATION: The roots are `pm1`*`aa` and `pm2`*`bb`, with `aa` and `bb` from 1..5, `bb` different from `aa`, and random signs `pm1` and `pm2`, so the roots are distinct non-zero integers between -5 and 5.
ANSWER TESTS: Right answer `ta5` = (x-`pm1`*`aa`)*(x-`pm2`*`bb`), tested with EqualComAss: the same two factors in any order. An answer equal in value but not in that factored form scores 0.
FEEDBACK: An answer equal to f(x) but not in factored form (such as the expanded quadratic) gets 0 and is told it has not been fully factorised. Any other wrong answer gets 0 and is shown the expansion of what the student entered, with the remark that it is not f(x). Penalty 0.1. The general feedback is headed "Worked Solution" and is written in steps (a) to (d): factor pairs of the constant term, a zero found by testing those factors, the factor theorem, and then "extracting" the factor from a cubic.
KEYWORDS: factorising quadratics; factor theorem; factors of the constant term, factorise quadratic, monic, integer roots, linear factors, factor theorem

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
