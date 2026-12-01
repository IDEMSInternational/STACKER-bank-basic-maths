GOAL: Find the principal needed now to reach a savings target with daily compounding over a few years.
DESCRIPTION: Erick wants N$A in t years from an account at r% APR compounded daily. The student enters the principal to 2 decimal places in one algebraic box.
STRUCTURE: One part, one tree `prt1`.
RANDOMIZATION: `amount` runs from 10000 to 80000 in steps of 4000. `intrest_rate` is one of 1.25, 2.25, ..., 10.25. `time` is from 2 to 8 years.
ANSWER TESTS: `ta_1` = A/(1 + r/365)^(365t) rounded to 2 decimal places. The answer must be given to exactly 2 decimal places (NumDecPlaces).
FEEDBACK: The tree gives right or wrong only. The worked solution states P = A/(1 + r/n)^(nt), substitutes the values, and gives the result.
KEYWORDS: compound interest formula, rearranging for the principal, daily compounding, rounding to 2 decimal places, compound interest, principal, present value, daily compounding, APR, savings, finance

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
