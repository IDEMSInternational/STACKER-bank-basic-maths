GOAL: Use a three-set Venn diagram to count the students in the overlaps of three campuses and those at exactly one campus.
DESCRIPTION: A word problem: a bus holds N students, some of whom are not UNAM students. For the rest, the text gives the numbers taking courses at the Main, HP and Katima campuses, at all three, at both Main and HP, and at both HP and Katima. The student counts, in five algebraic boxes: (a) Main and Katima; (b) Main and Katima but not HP; (c) Main and HP but not Katima; (d) HP and Katima but not Main; (e) exactly one campus.
STRUCTURE: Five independent parts, `prt1` to `prt5`, shown together. `prt1` is worth 3 marks, `prt2` 2, and the others 1 each.
RANDOMIZATION: `FnCnT` is 1 to 9. `FnConly` is 11 to 30. `CnTonly` and `TnFonly` are 11 to 30, each different from `FnConly`. `Fonly` is 31 to 60, and `Conly` and `Tonly` are 31 to 60, all different. `no_course` is 11 to 30. Every number in the text is a sum of these.
ANSWER TESTS: Algebraic equivalence against the keys: (a) CnTonly+FnCnT, (b) CnTonly, (c) TnFonly-FnCnT, (d) FnConly-FnCnT, (e) Fonly+Conly+Tonly.
FEEDBACK: Right or wrong only, with no messages. Penalty 0.1. The worked solution builds up JSXGraph Venn diagrams, highlighting each region as it is found.
KEYWORDS: three-set Venn diagrams; intersections and complements of sets; counting regions from totals and overlaps, Venn diagram, three sets, intersection, counting, word problem, students, campuses, set theory

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
