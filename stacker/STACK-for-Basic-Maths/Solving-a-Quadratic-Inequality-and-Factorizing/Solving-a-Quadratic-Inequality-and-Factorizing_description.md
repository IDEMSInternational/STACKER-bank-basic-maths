GOAL: (the authors' description, for now) This question involves solving a quadratic inequality and factorizing it, leading to two possible solutions.
Source: basic-maths/top/STACK-for-Basic-Maths/Solving-a-Quadratic-Inequality-and-Factorizing.xml (not stated)

DESCRIPTION: 3 parts: (1) one algebraic box; (2) one algebraic box; (3) one algebraic box. Its values are drawn at random, so each student gets their own. A worked solution is shown after the attempt.

STRUCTURE: Numbered parts:
(1) 
(2) 
(3) 

RANDOMIZATION: - a1: integer -6..4, not 0
- b1: rand_with_prohib(a1+1,6,[-a1,0])

ANSWER TESTS: Part 1: algebraic answer box; counts as right: ; right answer x<a1
Part 2: algebraic answer box; counts as right: ; right answer x>b1
Part 3: algebraic answer box; counts as right: any equivalent form; right answer (x-a1)*(x-b1)

FEEDBACK: Part 3: mistake `Sets(set_student_sol, set_wr_ineq)`, scores 0; mistake `Sets(set_student_sol, set_consistent_answer)`, scores 0.5; mistake `Sets(set_student_sol, set_wr_sign)`, scores 0.5
Marking: penalty 0.1; partial credit for named mistakes
Solution and hints: worked solution shown after the attempt
