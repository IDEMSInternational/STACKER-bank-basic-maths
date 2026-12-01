GOAL: Find a house's annual growth rate from two values ten years apart and use it to project the value five years later.
DESCRIPTION: A house worth N$V in one year is worth N$(V+30000) ten years later. Part i asks for the annual growth rate r as a decimal; part ii asks for the value five years after that at the same rate. Both answers to 2 decimal places, in algebraic boxes.
STRUCTURE: Two parts on one page. Part ii's tree is built from part i's answer.
RANDOMIZATION: `value_1` runs from 100000 to 200000 in steps of 10000. `y_1` is from 1960 to 2006. The gaps of 10 and 5 years are fixed.
ANSWER TESTS: Part i: `ta_1` = ((V+30000)/V)^(1/10) − 1 rounded to 2 decimal places (0.01, 0.02 or 0.03), and the answer must be given to exactly 2 decimal places. Part ii: `prt2` computes (V+30000)(1+ans1)^5 from the student's part i answer and compares it, rounded to whole dollars, with `ta_2`. It never reads the part ii box `ans2`.
FEEDBACK: Part ii's wrong-answer message says the student's growth rate is wrong and gives the correct one. The worked solution sets up V_f = V_i(1+r)^n, solves for r with a tenth root, then projects the value.
KEYWORDS: compound growth, solving for the rate with an nth root, exponential growth, rounding to 2 decimal places, growth rate, appreciation, compound growth, future value, house value, exponential, finance

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
