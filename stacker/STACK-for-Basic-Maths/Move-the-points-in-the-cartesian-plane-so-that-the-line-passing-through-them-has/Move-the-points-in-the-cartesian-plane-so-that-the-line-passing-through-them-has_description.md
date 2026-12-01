GOAL: (none)
Source: basic-maths/top/STACK-for-Basic-Maths/Move-the-points-in-the-cartesian-plane-so-that-the-line-passing-through-them-has.xml (not stated)

DESCRIPTION: One part, with 2 jsxgraph boxes. Its values are drawn at random, so each student gets their own.

STRUCTURE: Single part (answer boxes: ans1, ans2)

RANDOMIZATION: - mm: rand([-1,1])*rand([2,4,6])/rand([3,5])
- cc: (if mm<0 then 1 else -1)*(rand(4)+1)
- x1: integer -5..5, not tax1, tax2
- y1: integer -5..5, not tay1, tay2
- x2: integer -5..5, not x1, tax1, tax2
- y2: integer -5..5, not y1, tay1, tay2

ANSWER TESTS: Box ans1: jsxgraph answer box; counts as right: any equivalent form; right answer [tax1,tay1]
Box ans2: jsxgraph answer box; counts as right: any equivalent form; right answer [tax2,tay2]

FEEDBACK: box ans1: mistake `NumAbsolute(sans_c, (if mm<0 then 1 else -1)*(rand(4)+1)), where sans_c: coeff(expand(rhs(sans_equation)),x,0)`, scores 0.5; box ans1: mistake `NumAbsolute(sans_c, (if mm<0 then 1 else -1)*(rand(4)+1)), where sans_c: coeff(expand(rhs(sans_equation)),x,0)`, scores 0.25; box ans1: mistake `NumAbsolute(sans_m, rand([-1,1])*rand([2,4,6])/rand([3,5])), where sans_m: coeff(expand(rhs(sans_equation)),x,1)`, scores 0.5; box ans1: mistake `NumAbsolute(sans_m, rand([-1,1])*rand([2,4,6])/rand([3,5])), where sans_m: coeff(expand(rhs(sans_equation)),x,1)`, scores 0.25; box ans1: mistake `NumRelative(sans_m, mistake6), where sans_m: coeff(expand(rhs(sans_equation)),x,1)`, scores 0; box ans2: mistake `NumAbsolute(sans_c, (if mm<0 then 1 else -1)*(rand(4)+1)), where sans_c: coeff(expand(rhs(sans_equation)),x,0)`, scores 0.5; box ans2: mistake `NumAbsolute(sans_c, (if mm<0 then 1 else -1)*(rand(4)+1)), where sans_c: coeff(expand(rhs(sans_equation)),x,0)`, scores 0.25; box ans2: mistake `NumAbsolute(sans_m, rand([-1,1])*rand([2,4,6])/rand([3,5])), where sans_m: coeff(expand(rhs(sans_equation)),x,1)`, scores 0.5; box ans2: mistake `NumAbsolute(sans_m, rand([-1,1])*rand([2,4,6])/rand([3,5])), where sans_m: coeff(expand(rhs(sans_equation)),x,1)`, scores 0.25; box ans2: mistake `NumRelative(sans_m, mistake6), where sans_m: coeff(expand(rhs(sans_equation)),x,1)`, scores 0
Marking: penalty 0; partial credit for named mistakes
