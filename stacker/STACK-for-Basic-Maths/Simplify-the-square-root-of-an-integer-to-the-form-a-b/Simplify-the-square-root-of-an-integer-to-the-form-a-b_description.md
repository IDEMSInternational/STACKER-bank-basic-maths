GOAL: (none)
Source: basic-maths/top/STACK-for-Basic-Maths/Simplify-the-square-root-of-an-integer-to-the-form-a-b.xml (not stated)

DESCRIPTION: 4 parts: (1) one algebraic box; (2) one algebraic box; (3) one algebraic box; (4) one algebraic box. Its values are drawn at random, so each student gets their own.

STRUCTURE: Numbered parts:
(1) 
(2) 
(3) 
(4) 

RANDOMIZATION: - aa: ev(rand(4)+2,simp)
- p1: one of 2, 3, 5
- p2: one of 2, 3, 5
- bb: integer 2..3, not p2
- cc: integer 2..6, not p2, ev(bb^2, simp)
- p3: one of 2, 3, 5, 7, 11
- ee: integer 2..10, not p3, ev(2*p3, simp), ev(3*p3, simp), ev(4*p3, simp), ev(5*p3, simp)
- p4: one of 2, 3, 5, 7
- p5: integer 2..7, not 4, 6, p4
- hh: ev(rand(5)+2,simp)

ANSWER TESTS: Part 1: algebraic answer box; counts as right: exactly as written, up to order; right answer aa*sqrt(p1)
Part 2: algebraic answer box; counts as right: exactly as written, up to order; right answer ev(bb^2+cc-dd,simp)*sqrt(p2)
Part 3: algebraic answer box; counts as right: exactly as written, up to order; right answer ev(ee*sqrt(p3),simp)/ev((gg*p3),simp)
Part 4: algebraic answer box; counts as right: exactly as written, up to order; right answer if ii=1 then unsimpta4 else (ev(hh/ii,simp)+ev(hh/ii,simp)*sqrt(ev(p4*p5,simp)))/ev(ev(p4*p5-1,simp)/ii,simp)

FEEDBACK: Marking: penalty 0.1
