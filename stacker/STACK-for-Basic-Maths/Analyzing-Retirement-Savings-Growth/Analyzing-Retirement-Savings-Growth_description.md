GOAL: Find a deposit's value after 25 years with monthly compounding, then how much more continuous compounding would earn.
DESCRIPTION: Pauline deposits N$P at r% APR in a given year. Part i asks for the value 25 years later with monthly compounding; part ii asks for the extra amount if compounding were continuous. Both answers are numbers to 2 decimal places, in algebraic boxes.
STRUCTURE: Two parts on one page. Part ii's tree is built from part i's answer.
RANDOMIZATION: `principal` runs from 10000 to 20000 in steps of 200. `intrest_rate` is one of 1.25, 2.25, ..., 10.25. The start year `y_1` is from 2000 to 2026, and the term is always 25 years.
ANSWER TESTS: Part i: `ta_1` = P(1 + r/12)^300 rounded to 2 decimal places. The answer must be given to exactly 2 decimal places (NumDecPlaces). Part ii: `prt2` computes the continuous-compounding value minus the student's part i answer and compares it, rounded to the nearest whole number, with the model `ta_2`. It never reads the part ii box `ans2`, so part ii's mark depends only on part i.
FEEDBACK: Part i is right or wrong. Part ii's wrong-answer message tells the student their part i answer is wrong and gives the correct monthly value. The worked solution states both formulas, substitutes the values, and subtracts.
KEYWORDS: compound interest formula, continuous compounding with e, percentages as decimals, rounding to 2 decimal places, compound interest, monthly compounding, continuous compounding, APR, savings, future value, finance

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
