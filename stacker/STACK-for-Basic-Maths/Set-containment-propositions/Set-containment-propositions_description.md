GOAL: The student recognises a valid element-based proof of a basic set statement among three candidate proofs, for two statements.
DESCRIPTION: The student is asked to prove two statements about sets A and B in a universal set U, each shown as part (i) and part (ii). For each, a radio list offers three written proofs and the student picks the valid one. The five possible statements are: A ∩ B ⊆ A; A ⊆ A ∪ B; B ⊆ A ⟹ A ∪ B = A; if A ∪ B = A then B ⊆ A; if A ⊆ B then A \ B = ∅. Two boxes, both radio.
STRUCTURE: Two independent parts shown together, each with its own tree (`prt1`, `prt2`); neither depends on the other.
RANDOMIZATION: `option_1` is drawn from 1 to 5 and picks the statement and its three proofs for part (i); `option_2` is drawn from 1 to 5 excluding `option_1`, so the two parts always show different statements. The order of the three proofs within each statement is fixed.
ANSWER TESTS: Each part is right only when the keyed proof is chosen (`mcq_correct(ta_1)[1]`, `mcq_correct(ta_2)[1]`); 1 mark each. The keyed option is the second for statement 1, the third for statement 2, and the first for statements 3, 4 and 5.
FEEDBACK: No mistake is recognised; a wrong choice scores 0. `prt1` is quiet, so part (i) shows no right/wrong message while part (ii) does. Penalty 0.1 per extra try. The worked solution shows the correct proof for each of the two drawn statements.
KEYWORDS: subset; intersection; union; set difference; element-chasing proof; proof by contradiction, proof, subset, containment, union, intersection, set difference, element argument

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
