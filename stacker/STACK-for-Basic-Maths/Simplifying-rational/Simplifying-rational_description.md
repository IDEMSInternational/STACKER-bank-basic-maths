GOAL: The student divides one algebraic fraction by another by multiplying by the reciprocal and cancelling the common linear factor.
DESCRIPTION: The student simplifies cc(x - bb^2)/(x + aa^2) ÷ dd(x - bb^2)/(x - cc^2), with the second fraction in brackets when dd is negative, and types the result into one algebraic box.
STRUCTURE: One part, one box, one tree (`prt1`).
RANDOMIZATION: `aa` and `bb` are integers from 2 to 6; `cc` is from -5 to 5, not `aa`, `bb` or 0; `dd` is from -5 to 5, not `aa`, `bb`, 0 or `cc`. If `cc` = -`bb`, the second fraction collapses to the constant `dd`.
ANSWER TESTS: The key `ta_1` is ratsimp(`frac1`/`frac2`), which is cc(x - cc^2)/(dd(x + aa^2)) in expanded, ratsimp-normalised form. It is checked with EqualComAss, so only that structure, up to order, scores 1.
FEEDBACK: Node 1 is meant to recognise dividing the fractions "directly" and give a hint to see the worked solution, for 0 marks. A wrong answer otherwise gets no feedback. Penalty 0.1. The worked solution rewrites the division as multiplication by the reciprocal, cancels, and gives the key.
KEYWORDS: algebraic fractions; dividing fractions; reciprocal; cancelling common factors, algebraic fractions, divide fractions, reciprocal, cancel factors, rational expression, simplify

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
