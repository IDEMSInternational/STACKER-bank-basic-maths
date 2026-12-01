GOAL: (the authors' description, for now) This question involves set theory and asks students to find sets and elements based on given conditions. The question includes finding possible elements for sets \(B\) and \(C\), determining an element in the complement of set \(A\), and calculating the cardinality of the union of sets \(D\) and \(C\). The question provides the necessary information and guides the students through the steps.
Source: basic-maths/top/STACK-for-Basic-Maths/Set-Operations-and-Cardinality-Calculations-in-Set-Theory.xml (not stated)

DESCRIPTION: 4 parts: (1) 4 algebraic boxes; (2) 2 algebraic boxes; (3) one algebraic box; (4) one algebraic box. Its values are drawn at random, so each student gets their own. A worked solution is shown after the attempt.

STRUCTURE: Numbered parts:
(1)  (answer boxes: ans1, ans2, ans3, ans4)
(2)  (answer boxes: ans5, ans6)
(3) 
(4) 

RANDOMIZATION: - aa: integer 1..20
- bb: integer 1..20, not aa
- cc: integer 1..20, not aa, bb
- dd: integer 1..20, not aa, bb, cc
- ee: integer 1..20, not aa, bb, cc, dd
- ff: integer 1..20, not aa, bb, cc, dd, ee
- gg: integer 2..9

ANSWER TESTS: Part 1, box ans1: algebraic answer box; counts as right: any equivalent form; right answer rand(20)+1
Part 1, box ans2: algebraic answer box; counts as right: any equivalent form; right answer rand_with_prohib(1, 20, [aa])
Part 1, box ans3: algebraic answer box; counts as right: any equivalent form; right answer rand_with_prohib(1, 20, [aa,bb])
Part 1, box ans4: algebraic answer box; counts as right: any equivalent form; right answer 21
Part 2, box ans5: algebraic answer box; counts as right: any equivalent form; right answer rand(20)+1
Part 2, box ans6: algebraic answer box; counts as right: any equivalent form; right answer rand_with_prohib(1, 20, [aa])
Part 3: algebraic answer box; counts as right: any equivalent form; right answer 21
Part 4: algebraic answer box; counts as right: any equivalent form; right answer gg+1

FEEDBACK: Marking: penalty 0
Solution and hints: worked solution shown after the attempt
