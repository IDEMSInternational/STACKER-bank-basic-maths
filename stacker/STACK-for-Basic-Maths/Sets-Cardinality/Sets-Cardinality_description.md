GOAL: (none)
Source: basic-maths/top/STACK-for-Basic-Maths/Sets-Cardinality.xml (not stated)

DESCRIPTION: 2 parts: (1) one algebraic box; (2) 2 algebraic boxes. Its values are drawn at random, so each student gets their own.

STRUCTURE: Numbered parts:
(1) 
(2)  (answer boxes: ans2, ans3)

RANDOMIZATION: - aa: integer 1..12
- bb: integer 1..12, not aa
- cc: integer 1..12, not aa, bb
- dd: integer 1..12, not aa, bb, cc
- ee: integer 1..12, not aa, bb, cc, dd
- ff: integer 1..12, not aa, bb, cc, dd, ee
- gg: integer 1..12, not aa, bb
- hh: integer 1..12, not aa, bb, gg
- ii: integer 1..12, not aa, bb, gg, hh
- jj: integer 1..12, not aa, bb, gg, hh, ii
- kk: integer 2..5
- ll: integer 3..5
- mm: dumlist1[1]+2+rand(2)

ANSWER TESTS: Part 1: algebraic answer box; counts as right: any equivalent form; right answer cardinality(intAB)
Part 2, box ans2: algebraic answer box; counts as right: any equivalent form; right answer {}
Part 2, box ans3: algebraic answer box; counts as right: any equivalent form; right answer {}

FEEDBACK: Part 2: box ans2: mistake `carde = rand(3)+3, where carde: cardinality(ans3)`, scores 0; box ans3: mistake `carde = rand(3)+3, where carde: cardinality(ans3)`, scores 0
Marking: penalty 0.1
