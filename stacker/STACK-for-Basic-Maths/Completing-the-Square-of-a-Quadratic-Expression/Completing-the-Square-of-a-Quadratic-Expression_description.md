GOAL: Rewrite an expanded monic quadratic in completed-square form (v+a)^2+b.
DESCRIPTION: The student sees an expanded quadratic such as x^2+6x+4 and types it in the form (x+a)^2+b. One algebraic box.
STRUCTURE: One part.
RANDOMIZATION: The variable is one of x, y, z, t; a and b are each a nonzero integer from -9 to 9 (a value 1 to 9 times a random sign).
ANSWER TESTS: The answer is (v+a)^2+b. The CompSquare test (with the variable as option) requires an equivalent expression written in completed-square form; the expanded quadratic itself is rejected (a test case checks this). The input requires lowest terms and checks the answer type.
FEEDBACK: Right scores 1, anything else 0, with no message for wrong answers. The general feedback gives a worked solution: add and subtract a^2 to make a perfect square, then collect into (v+a)^2+b. Penalty 0.1.
KEYWORDS: completing the square, expanding a squared bracket, quadratic expressions, completing the square, quadratic, vertex form, perfect square, algebra

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
