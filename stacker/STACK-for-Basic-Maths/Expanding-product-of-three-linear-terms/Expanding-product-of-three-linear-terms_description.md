GOAL: The student multiplies out three two-term brackets and collects like terms.
DESCRIPTION: The student expands and simplifies a product such as (2x − 3)(1 + 5x)(4x − 7) in one letter, or a two-letter version such as (2p − q)(3p + 4)(q − 5). There is one algebraic box.
STRUCTURE: One part with one box and one tree, `prt1`.
RANDOMIZATION: `no_vars` is 1 or 2. With one variable, the letter is drawn from a, b, c, u, v, w, x, y, z and all three brackets are (letter, 1). With two, the pair is from [a,b], [p,q], [s,t], [u,v], [x,y] and the brackets are (v1, v2), (v1, 1) and (v2, 1), in random order. Terms are shuffled inside each bracket. `coeff1`, `coeff3` and `coeff5` are 1..8; `coeff2`, `coeff4` and `coeff6` are non-zero in −8..8.
ANSWER TESTS: The answer `ta1` is the expanded product. It must match exactly, up to order (EqualComAss).
FEEDBACK: An exact match scores 1. Everything else scores 0, with diagnosis. An equivalent unexpanded answer gets "not in the correct form". A single sign error among the eight terms of the full expansion gets the full expansion with the faulty term in red. A sign slip while multiplying brackets 1 and 2, 2 and 3, or 1 and 3 gets that partial expansion shown with the faulty term in red. The worked solution expands the first two brackets, then multiplies by the third and collects. The penalty is 0.1.
KEYWORDS: expanding brackets; distributive law; product of three binomials; collecting like terms; sign rules, expand, three brackets, linear factors, binomials, cubic, like terms, sign error, distributive law

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
