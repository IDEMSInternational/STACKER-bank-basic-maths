GOAL: Decide whether a given integer is a zero of a cubic by substituting it and checking whether the result is 0.
DESCRIPTION: The student sees f(x) = an expanded cubic and a value such as x = -3, and types yes or no in a text box.
STRUCTURE: One part.
RANDOMIZATION: The cubic is (x∓a)(x∓b)(x∓c) expanded, with a, b, c from 1 to 5 (a ≠ b, c may repeat one) and random signs; the test value is ±1 to ±5, so "yes" comes up in roughly a third of variants or less.
ANSWER TESTS: StringSloppy against "yes" or "no", ignoring case and spaces.
FEEDBACK: Right 1, wrong 0. A wrong answer shows the worked substitution (also in the general feedback): f(value) written term by term, then evaluated, and the conclusion. Penalty 0.1.
KEYWORDS: polynomial evaluation; zeros of a function; factor theorem; arithmetic with negative numbers, zero of a function, root, cubic polynomial, substitution, evaluate polynomial, factor theorem, yes or no

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
