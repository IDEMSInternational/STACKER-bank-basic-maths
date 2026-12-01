GOAL: The student factorises fully using a common factor and a difference of squares, and a quartic difference of squares.
DESCRIPTION: Two parts, each with an algebraic box. (a) Factorise a·b³ − k·a³·b with k a square (4, 16, 36 or 64), e.g. ab³ − 16a³b = ab(b − 4a)(b + 4a). (b) Factorise m²·x⁴ − y⁴ with m in 2, 4, 6, 8, e.g. 16x⁴ − y⁴.
STRUCTURE: Two independent parts shown together, marked by `prt1` and `prt2`.
RANDOMIZATION: `const` and `const1` are each (2, 4, 6 or 8)², drawn separately.
ANSWER TESTS: (a) The answer is `s2` = a·b·(b − s1·a)(b + s1·a). (b) The answer is `sol3` = (sqrt(m)·x − y)(sqrt(m)·x + y)(m·x² + y²). Both parts accept any algebraically equivalent answer, so the unfactorised expression itself scores. In (b), node 1 compares with the partial factorisation (m·x² − y²)(m·x² + y²), which is equivalent to `sol3`. A non-equivalent answer can never match it, so node 1 never gives anything.
FEEDBACK: Each part scores 1 or 0 with no mistake feedback. The worked solution takes out ab and then the difference of squares for (a). For (b) it shows two difference-of-squares steps. The penalty is 0.1.
KEYWORDS: common factors; difference of two squares; repeated factorisation, factorise, difference of squares, common factor, quartic, two variables, fully factorised

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
