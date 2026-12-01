GOAL: Decide whether a relation given by a linear rule from a finite set A into a set B is a function, and choose the right reason.
DESCRIPTION: The student is given A = {a, a+1, a+2, a+5}, a list B of rule values, and f = {(a,b) ∈ A×B : b = c a + d}. The student picks one of three statements from radio buttons: f is not a function because some element of A has no image in B; f is a function; f is not a function because an element has several images.
STRUCTURE: One part, one tree `prt1`.
RANDOMIZATION: `a1` is an integer from 1 to 3, `coeff_a` (c) from 1 to 4, and `const_func_b` (d) from 1 to 4 but not equal to c. The order of the three options is shuffled.
ANSWER TESTS: The right option is always the first statement, because f(a+5) is never in B.
FEEDBACK: The reason "several images" gets 0, with the message that f is indeed not a function but each element has a unique image. "f is a function" gets 0, with the message that some element of A has no image in B. The worked solution checks each element of A and finds that the last one maps outside B.
KEYWORDS: definition of a function, relations as sets of ordered pairs, substituting into a linear rule, set membership, function, relation, domain, codomain, sets, ordered pairs, definition

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
