GOAL: The student multiplies a two-term bracket by a three-term bracket and collects like terms.
DESCRIPTION: The student expands and simplifies a product such as (3x − 2)(5 + 4x² − x) in one letter, or a two-letter version such as (2p − 3q)(4q + p − 5). There is one algebraic box.
STRUCTURE: One part with one box and one tree, `prt1`.
RANDOMIZATION: `no_vars` is 1 or 2. With one variable, the letter is drawn from a, b, c, u, v, w, x, y, z and the brackets are (letter, 1) times (letter², letter, 1). With two, the pair is from [a,b], [p,q], [s,t], [u,v], [x,y] and the brackets are (v1, v2) times (v1, v2, 1). The order of terms inside each bracket is shuffled. `coeff1` and `coeff3` are 1..8 and differ from each other; `coeff2`, `coeff4` and `coeff5` are non-zero in −8..8.
ANSWER TESTS: The answer `ta1` is the expanded product. It must match exactly, up to order of terms and factors (EqualComAss), so it has to be expanded and collected.
FEEDBACK: An exact match scores 1. An equivalent answer not in expanded, collected form scores 0, with a message to multiply out and collect like terms. Wrong answers score 0 with no message. The worked solution lists the six products and then the collected result. The penalty is 0.1.
KEYWORDS: expanding brackets; distributive law; collecting like terms; polynomials in one or two variables, expand, multiply brackets, linear times quadratic, like terms, distributive law, polynomial, two variables

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
