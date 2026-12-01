GOAL: The student reads a stretched and shifted sine graph in degrees and writes it both as a·sin(x - b) and as a·cos(x - b).
DESCRIPTION: The student is shown a JSXGraph plot with x in degrees. Part 1 asks for f(x) = a·sin(x - b), with a the amplitude and b an integer. Part 2 asks for the same graph as a·cos(x - b), with a and b integers. Each part has one algebraic box.
STRUCTURE: Two parts shown together, each with its own tree (`prt1`, `prt2`). Both describe the same graph.
RANDOMIZATION: `aa` is drawn from 2 to 4. `bb` is k·pi/4 for k from 1 to 7, so the shift is a multiple of 45° from 45° to 315°.
ANSWER TESTS: Part 1: aa·sin(x - b) with b = 45k. Five forms are accepted, one per node: b, b + 180 with a negative amplitude, b - 360, b - 180 with a negative amplitude, and b - 540 with a negative amplitude. Part 2: aa·cos(x - 90 - b), with five matching forms. Maxima treats the arguments as radians, so the forms that are equal in degrees have to be listed one by one.
FEEDBACK: No mistakes are recognised and no feedback text is set. The worked solution reads a from the maximum and b from the rising zero crossing for sine. For cosine it reads b from the shift of the maximum, reduced to below 360.
KEYWORDS: amplitude; phase shift as a horizontal translation; sine and cosine graphs in degrees; cosine as sine shifted by 90 degrees; periodicity, phase shift, horizontal translation, amplitude, sine, cosine, degrees, trigonometric graph, transformation

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
