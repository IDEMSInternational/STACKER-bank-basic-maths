GOAL: (none)
Source: basic-maths/top/STACK-for-Basic-Maths/Solve-the-geometric-sequence-progression.xml (not stated)

DESCRIPTION: 5 parts: (1) one algebraic box; (2) one algebraic box; (3) one algebraic box; (4) one numerical box; (5) one algebraic box. Its values are drawn at random, so each student gets their own.

STRUCTURE: Numbered parts:
(1) 
(2) 
(3)  (may use the answer of part 2: follow-through)
(4)  (may use the answer of part 2: follow-through)
(5)  (may use the answer of part 2: follow-through)

RANDOMIZATION: - defvar: integer 5..9
- aa: (rand(5)+1)*defvar
- pmd: one of -1, 1
- defvar2: integer 1..4
- ranvar: integer 1..20
- nn: integer 20..39
- num: integer 5..9

ANSWER TESTS: Part 1: algebraic answer box; counts as right: any equivalent form; right answer aa
Part 2: algebraic answer box; counts as right: exactly as written, up to order; right answer rr
Part 3: algebraic answer box; counts as right: exactly as written, up to order; right answer a*r^(n-1)
Part 4: numerical answer box; counts as right: rounded to 2 decimal places; right answer dispdp(ta4,2)
Part 5: algebraic answer box; counts as right: exactly as written, up to order; right answer if abs(rr)<1 then aa/(1-rr) else no

FEEDBACK: Part 1: mistake `1 = 1`, scores 0
Part 2: mistake `abs(ta2)`, scores 0.25; mistake `1 = 1`, scores 0
Part 3: mistake `an`, scores 0.5; mistake `ans1*ans2^(n-1)`, scores 0.5; mistake `1 = 1`, scores 0
Part 4: mistake `ans1*(ans2^num-1)/(ans2-1)`, scores 0.5; mistake `1 = 1`, scores 0
Part 5: mistake `ans1/(1-ans2)`, scores 0.5; mistake `1 = 1`, scores 0
Marking: penalty 0.1; partial credit for named mistakes; follow-through
