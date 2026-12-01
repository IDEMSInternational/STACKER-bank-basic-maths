GOAL: (the authors' description, for now) Find several x-values on the graph of the trigonometric function y=f(x)=tan(x) or y=cos(x) or y=sin(x) and and the point on the graph at an angle x=a° using the periodicity of the tangent function to find three other angles in the range −540° < x < 720.
Source: basic-maths/top/STACK-for-Basic-Maths/Find-several-x-values-on-the-graph-of-the-trigonometric-function-y-f-x-tan-x-or.xml (not stated)

DESCRIPTION: 3 parts: (1) one algebraic box; (2) one algebraic box; (3) one algebraic box. Its values are drawn at random, so each student gets their own. A worked solution is shown after the attempt.

STRUCTURE: Numbered parts:
(1) 
(2) 
(3) 

RANDOMIZATION: - angdeg: integer 20..70, not 30, 45, 60
- fx: one of sin(x), cos(x), tan(x)

ANSWER TESTS: Part 1: algebraic answer box; counts as right: has the property: all_correct; right answer if fx=sin(x) then angdeg+360 elseif fx=cos(x) then 360+angdeg else 180+angdeg
Part 2: algebraic answer box; counts as right: has the property: all_correct; right answer if fx=sin(x) then angdeg-360 elseif fx=cos(x) then angdeg-360 else -180+angdeg
Part 3: algebraic answer box; counts as right: has the property: all_correct; right answer if fx=sin(x) then 180-angdeg elseif fx=cos(x) then -angdeg else angdeg+360

FEEDBACK: Part 1: mistake `numans = 3, where numans: cardinality(setans)`, scores 0; mistake `distans = 1, where distans: cardinality(intersect(setans,{angdeg}))`, scores 0; mistake `sin(x) = rand([sin(x),cos(x),tan(x)])`, scores 0; mistake `cos(x) = rand([sin(x),cos(x),tan(x)])`, scores 0; mistake `tan(x) = rand([sin(x),cos(x),tan(x)])`, scores 0
Part 2: mistake `numans = 3, where numans: cardinality(setans)`, scores 0; mistake `distans = 1, where distans: cardinality(intersect(setans,{angdeg}))`, scores 0; mistake `sin(x) = rand([sin(x),cos(x),tan(x)])`, scores 0; mistake `cos(x) = rand([sin(x),cos(x),tan(x)])`, scores 0; mistake `tan(x) = rand([sin(x),cos(x),tan(x)])`, scores 0
Part 3: mistake `numans = 3, where numans: cardinality(setans)`, scores 0; mistake `distans = 1, where distans: cardinality(intersect(setans,{angdeg}))`, scores 0; mistake `sin(x) = rand([sin(x),cos(x),tan(x)])`, scores 0; mistake `cos(x) = rand([sin(x),cos(x),tan(x)])`, scores 0; mistake `tan(x) = rand([sin(x),cos(x),tan(x)])`, scores 0
Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
