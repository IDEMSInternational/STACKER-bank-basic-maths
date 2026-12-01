GOAL: The student multiplies two three-term brackets and collects like terms.
DESCRIPTION: The student expands and simplifies a product such as (3x² − 2x + 5)(4 + x² − 6x) in one letter, or (2p + 3q − 1)(q − 4p + 5) in two letters. There is one algebraic box.
STRUCTURE: One part with one box and one tree, `prt1`.
RANDOMIZATION: `no_vars` is 1 or 2. With one variable, the letter is drawn from a, b, c, u, v, w, x, y, z and both brackets are (letter², letter, 1). With two, the pair is from [a,b], [p,q], [s,t], [u,v], [x,y] and both brackets are (v1, v2, 1). Terms are shuffled in each bracket. `coeff1` and `coeff4` are 1..8, and the other coefficients are non-zero in −8..8 and differ from the others in their bracket.
ANSWER TESTS: The answer `ta1` is the expanded product. It must match exactly, up to order (EqualComAss).
FEEDBACK: An exact match scores 1. An equivalent answer not fully expanded and collected scores 0, with a message to multiply out and collect like terms. Wrong answers score 0 with no message. The worked solution lists the nine products and the collected result. The penalty is 0.1.
KEYWORDS: expanding brackets; distributive law; collecting like terms; polynomials in one or two variables, expand, multiply brackets, quadratic times quadratic, trinomials, like terms, distributive law, polynomial

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
