GOAL: The student finds the term with a given power of x in the binomial expansion of (a x^2 - b/x)^n.
DESCRIPTION: The student is asked for the x^p term in the expansion of an expression such as (3x^2 - 4/x)^5, and enters the whole term (coefficient times power of x) in one algebraic box.
STRUCTURE: One part, one box `ans3`, one tree `prt3`.
RANDOMIZATION: `aa` from 2..4, `bb` from 2..5 (not `aa`), `nn` from 2..6. The target power `nn2` = `nn` - (2..4) is redrawn until 2`nn`-`nn2` is divisible by 3, so a term with that power exists. The power can be 0 or negative (e.g. an x^0 or x^-2 term).
ANSWER TESTS: Right answer `ta3` = C(`nn`,r)·`aa`^(`nn`-r)·(-`bb`)^r·x^`nn2`, where r = (2`nn`-`nn2`)/3; any equivalent form.
FEEDBACK: The same term with the sign lost (when r is odd) gets 0.5 and is reminded that the second term is negative. Anything else gets 0 with no message. Penalty 0.1. The general feedback is a worked solution: the general term, the power of x as 2n - 3r, solving for r, then evaluating the term.
KEYWORDS: binomial theorem; general term; laws of indices; binomial coefficients, binomial expansion, general term, specific term, coefficient, binomial theorem, negative powers

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
