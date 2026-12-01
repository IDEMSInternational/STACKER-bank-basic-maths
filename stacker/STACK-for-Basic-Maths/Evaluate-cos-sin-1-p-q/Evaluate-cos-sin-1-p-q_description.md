GOAL: The student finds the exact value of a trig function of an inverse trig function at a special value, e.g. sin(arccos(1/2)) or cos(arcsin(sqrt(2)/2)).
DESCRIPTION: The student is asked to evaluate either sin(arccos(v)) or cos(arcsin(v)) in exact form, where v is 1/2, sqrt(3)/2 or sqrt(2)/2, and is reminded that a square root is typed sqrt(a). There is one algebraic box for the exact value. Decimals are not allowed.
STRUCTURE: One part with one box and one tree, `prt1`.
RANDOMIZATION: `aa` is one of 1, sqrt(3), sqrt(2), so the argument is `aa`/2. `bb` is 1 or 2 and picks the composition: sin of arccos (`bb`=1) or cos of arcsin (`bb`=2). That gives six variants.
ANSWER TESTS: The answer `ta2` is the simplified value (sqrt(3)/2, 1/2 or 1/sqrt(2)). Any algebraically equivalent form is accepted, so both sqrt(2)/2 and 1/sqrt(2) score.
FEEDBACK: A right answer scores 1 and a wrong one 0. No mistakes are recognised. Whatever the answer, the second node shows a two-line worked solution: it gives the inner angle in degrees (`ta1`, e.g. 60), then the outer function at that angle, which equals `ta22`. `ta22` is set to sqrt(2)/2 for the 45-degree case so that case displays nicely. The general feedback is empty. The penalty is 0.1.
KEYWORDS: inverse trigonometric functions; exact values of sine and cosine at 30, 45 and 60 degrees; composition of functions; surds, inverse trigonometric, arcsin, arccos, exact value, composition, sine, cosine, special angles, surds

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
