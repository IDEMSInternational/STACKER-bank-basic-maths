GOAL: (the authors' description, for now) Solve the trigonometric equation using the trigonometric identities and the double angle formula, by expressing it interms of sin(2⋅x) in terms of sin(x).
Source: basic-maths/top/STACK-for-Basic-Maths/Solve-the-trigonometric-equation-using-the-trigonometric-identities-and-the-doub.xml (not stated)

DESCRIPTION: One part, with 4 algebraic boxes. Its values are drawn at random, so each student gets their own. A worked solution is shown after the attempt.

STRUCTURE: Single part (answer boxes: ans10, ans7, ans8, ans9)

RANDOMIZATION: - aa: integer 5..16
- bb: integer 2..11
- fx1: one of sin(x), cos(x)

ANSWER TESTS: Box ans10: algebraic answer box; counts as right: any equivalent form; right answer float(round(float(ta9+180)*100)/100)
Box ans7: algebraic answer box; counts as right: any equivalent form; right answer if fx1=sin(x) then 0 else 90
Box ans8: algebraic answer box; counts as right: any equivalent form; right answer if fx1=sin(x) then 180 else 270
Box ans9: algebraic answer box; counts as right: any equivalent form; right answer if fx1=sin(x) then float(round(float(atan(-2*bb/aa)*180/%pi)*100)/100+180) else float(round(float(atan(-aa/(2*bb))*180/%pi)*100)/100+180)

FEEDBACK: box ans10: mistake `somecorr6 = 1, where somecorr6: if cardinality(corrans6)>1 then 1 else 0`, scores 0.5; box ans10: mistake `fx1 = sin(x)`, scores 0; box ans10: mistake `fx1 = cos(x)`, scores 0; box ans7: mistake `somecorr6 = 1, where somecorr6: if cardinality(corrans6)>1 then 1 else 0`, scores 0.5; box ans7: mistake `fx1 = sin(x)`, scores 0; box ans7: mistake `fx1 = cos(x)`, scores 0; box ans8: mistake `somecorr6 = 1, where somecorr6: if cardinality(corrans6)>1 then 1 else 0`, scores 0.5; box ans8: mistake `fx1 = sin(x)`, scores 0; box ans8: mistake `fx1 = cos(x)`, scores 0; box ans9: mistake `somecorr6 = 1, where somecorr6: if cardinality(corrans6)>1 then 1 else 0`, scores 0.5; box ans9: mistake `fx1 = sin(x)`, scores 0; box ans9: mistake `fx1 = cos(x)`, scores 0
Marking: penalty 0.1; partial credit for named mistakes
Solution and hints: worked solution shown after the attempt
