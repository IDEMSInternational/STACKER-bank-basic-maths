GOAL: (the authors' description, for now) Given the rational expression the least common multiple (LCM) of the denominators in the expression, we need to factorize the denominators and then determine the highest power for each factor and perform the indicated operations and simplify the expression
Source: basic-maths/top/STACK-for-Basic-Maths/Rational-expression_7a.xml (not stated)

DESCRIPTION: 2 parts: (1) one algebraic box; (2) one algebraic box. Its values are drawn at random, so each student gets their own. A worked solution is shown after the attempt.

STRUCTURE: Numbered parts:
(1) 
(2) 

RANDOMIZATION: - num_first_frac: integer 1..7 step 2
- coef_den_first: one of 2, 4
- num_second_frac: integer 2..12 step 2
- coef_den_second: integer 1..12 step 2
- num_third_frac: integer 1..12 step 2
- coef_den_third: one of 2, 4
- ta_2: random_permutation([[0, false],[ R^2,false],[minf, false],[inf,false],[oo(minf,0), true],[oo(0,inf), true]])

ANSWER TESTS: Part 1: algebraic answer box; counts as right: any equivalent form; right answer lcm(den_first_frac,den_second_frac,den_third_frac)
Part 2: algebraic answer box; counts as right: any equivalent form; right answer ratsimp(expr_2+frac_3*a^2/a^2)

FEEDBACK: Part 2: mistake `ratsimp(((num_first_frac*b)/(den_first_frac*b))+((num_second_frac*a)/(den_second_frac*a)))`, scores 0
Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
