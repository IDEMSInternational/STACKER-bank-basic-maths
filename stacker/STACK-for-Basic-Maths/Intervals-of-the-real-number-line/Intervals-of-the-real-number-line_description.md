GOAL: The student shows three intervals on a number line by dragging endpoints into place, telling included endpoints from excluded ones.
DESCRIPTION: The student drags points on three JSXGraph number lines: (i) [a1, a2) with a filled and an open point; (ii) [b1, b2] \ {b3} with two filled points and an open one; (iii) (-∞, c2] ∩ [c1, +∞) with two filled points. The points snap to integers and are bound to hidden inputs.
STRUCTURE: Five trees: `prt1` and `prt2` for the two ends of (i); `prt4` for the removed point of (ii); `prt5` for both filled ends of (ii), in either order; `prt7` for both ends of (iii), in either order. The three number lines are independent.
RANDOMIZATION: `a1` is drawn from -7 to -2 and `a2` from 2 to 9. `b1` is drawn from 1 to 3, b2 = b1 + 4..6, and b3 = b2 - 1..3. `c1` is drawn from -2 to 2, with c2 = c1 + 2.
ANSWER TESTS: Each point's position [x, 0] must equal the endpoint exactly. The filled point must go on the included end and the open point on the excluded one. For the pairs of filled points either order is accepted.
FEEDBACK: Each tree has a short "correct" or "incorrect" message for its value. The worked solution writes each interval in set-builder notation, rewrites (ii) as [b1, b3) ∪ (b3, b2] and (iii) as [c1, c2], and draws each one.
KEYWORDS: interval notation; open and closed endpoints; number line; removing a point from an interval; intersection of two rays, intervals, interval notation, number line, closed endpoint, open endpoint, intersection, set difference, drag points, JSXGraph

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
