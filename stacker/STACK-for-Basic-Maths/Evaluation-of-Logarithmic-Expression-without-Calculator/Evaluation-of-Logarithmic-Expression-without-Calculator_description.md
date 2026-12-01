GOAL: The student evaluates log_a(a^n) without a calculator and shows the steps through the power rule and log_a(a) = 1.
DESCRIPTION: The student evaluates log_aa(cc), where cc = aa^bb (e.g. log_2 8), typing the working line by line in a reasoning-by-equivalence box. log_a b is entered as lg(b,a). The syntax hint suggests three lines: lg(...), =...*lg(...), =....
STRUCTURE: One part with one box and one tree, `prt1`.
RANDOMIZATION: `aa` is one of 2, 3, 4, 5, 6 and `bb` is 2 or 3. `cc` = `aa`^`bb`.
ANSWER TESTS: The model working `ta` is [lg(cc,aa), = bb·lg(aa,aa), = bb]. The tree compares lines exactly up to order of terms (EqualComAss), not by value. The last line must be "= bb". If it is, the second line must be "= bb·lg(aa,aa)" for the mark. If the second line is not that but is "= bb", the answer also scores 1.
FEEDBACK: Full working in the model form scores 1. If the last line is right but the second line is neither of the two accepted forms, the answer scores 0 with "You are not showing enough working". A node meant to say "your answer is correct but you are missing steps" compares the whole list to "= bb". All nodes are quiet. The worked solution goes log_a(cc) = log_a(a^bb) = bb·log_a(a) = bb·1 = bb. The penalty is 0.1.
KEYWORDS: logarithms; power rule for logarithms; log of the base equals 1; integer powers; line-by-line working, logarithm, evaluate without calculator, power rule, log base, exact value, working steps, reasoning by equivalence

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
