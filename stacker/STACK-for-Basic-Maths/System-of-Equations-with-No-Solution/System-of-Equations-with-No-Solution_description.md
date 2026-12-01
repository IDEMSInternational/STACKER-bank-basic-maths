GOAL: (the authors' description, for now) This question asks for two equations in the form ax + by = c that cannot be solved simultaneously, resulting in no solution.
Source: basic-maths/top/STACK-for-Basic-Maths/System-of-Equations-with-No-Solution.xml (not stated)

DESCRIPTION: 3 parts: (1) one algebraic box; (2) one algebraic box; (3) one textarea box. Its values are drawn at random, so each student gets their own. A worked solution is shown after the attempt.

STRUCTURE: Numbered parts:
(1) 
(2) 
(3) 

RANDOMIZATION: - aa: integer 1..3
- bb: integer 1..3
- cc_1: (rand(3)+1)
- cc_2: integer 1..3, not cc_1

ANSWER TESTS: Part 1: algebraic answer box; counts as right: any equivalent form; right answer aa*x+bb*y=bb*cc_1
Part 2: algebraic answer box; counts as right: any equivalent form; right answer aa*x+bb*y=bb*cc_2
Part 3: textarea answer box; counts as right: other: text matching a pattern; right answer "Choose two parallel lines (same slope for x and y) with different constants. \ Subtract the equations to obtain a contradiction such as 'zero equals three', \ hence there is no solution."

FEEDBACK: Part 1: mistake `grad_1 = grad_2, where grad_1: coeff(plot_ans1,x)`, scores 0; mistake `ans2`, scores 0.5
Part 2: mistake `grad_1 = grad_2, where grad_1: coeff(plot_ans1,x)`, scores 0; mistake `ans1 = ans2`, scores 0.5
Part 3: mistake `"(?i)different\\s*(constant | intercept)s? | c(1 | 2)\\s*(not\\s*equal | different)"`, scores 0.2; mistake `"(?i)subtract | eliminat(e | ion) | minus\\s*eq(uation)?\\s*(1 | 2)"`, scores 0.25; mistake `"(?i)(^ | \\b)0\\s*=\\s*\\d+\\b | contradiction | no\\s*solution(s)?"`, scores 0.25
Marking: penalty 0.1; partial credit for named mistakes
Solution and hints: worked solution shown after the attempt
