The passage component of two CtsUrns, `u1` and `u1`, can have four possible relations:

-  equality:  **u1 equals u2**
-  ordering: **u1 precedes u2 (= u2 follows u1)**
-  containment:  **u1 contains u2 (= u2 containedBy u1)**
-  overlapping:  **u1 precedesAndOverlaps u2 (= u2 followsAndOverlaps u1)**


Comparison of two text passages can be between two text nodes, a text node and a range, or two ranges.   

Comparison two text nodes can yield:


-  equality: **u1 equals u2**
-  ordering: **u1 precedes u2 (= u2 follows u1)**

Comparison of a range and a text node can yield:

-  equality: **u1 equals u2**
-  ordering: **u1 precedes u2 (= u2 follows u1)**
-  containment: **u1 contains u2 (= u2 containedBy u1)**


Comparison of two ranges can yield any of the five possible  relations:

-  equality:  **u1 equals u2**
-  ordering: **u1 precedes u2 (= u2 follows u1)**
-  containment:  **u1 contains u2 (= u2 containedBy u1)**
-  overlapping:  **u1 precedesAndOverlaps u2 (= u2 followsAndOverlaps u1)**
