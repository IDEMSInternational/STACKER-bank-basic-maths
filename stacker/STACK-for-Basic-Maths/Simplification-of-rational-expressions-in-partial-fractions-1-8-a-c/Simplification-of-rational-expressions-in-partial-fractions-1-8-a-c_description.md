GOAL: The student splits a rational function whose denominator has three linear factors, x, (c1·x + c2) and (x + c3), into three partial fractions.
DESCRIPTION: The student is shown a single factored rational function in x and fills three boxes joined by plus signs, one partial fraction each, for example −3/x + 5/(2x + 3) + 4/(x + 2). Three algebraic boxes.
STRUCTURE: One part with three boxes marked together by one tree (`prt2`) on their sum, so the order of the three fractions across the boxes does not matter.
RANDOMIZATION: `const_1` from 2 to 6, `const_2` from 1 to 5, `const_3` from 1 to 4; numerators `zz1`, `zz2`, `zz3` from −7 to 7, not 0. No condition keeps the factors distinct or the fractions in lowest terms. `const_4` is drawn but not used.
ANSWER TESTS: Full marks when the sum of the three boxes matches zz1/x + zz2/(c1·x + c2) + zz3/(x + c3) under the strict form test (equal up to order and grouping).
FEEDBACK: A sum that is equivalent but not in that form scores 0.5 with "equivalent but not written in full partial fractions". If one or two boxes match a key fraction exactly, 0.5, with a list of the right and wrong fractions and the sum shown not to equal the expression. Otherwise 0 with "None of your answers are correct". Penalty 0.1 per extra try. The worked solution sets up A/x + B/(c1·x + c2) + C/(x + c3), equates numerators and substitutes x = 0, x = −c3 and x = −c2/c1 to find the constants.
KEYWORDS: partial fractions; distinct linear factors; equating numerators; substituting roots to find constants, partial fractions, decompose, rational function, linear factors, cover-up, three fractions

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
