#   CTS URNs

For CTS URNs, the logic of URN comparison is determined by the comparison of the two independent hierarchical components identifying work and passage.  The comparison of each component inolves comparing each hierarchical element in the component for the first URN to the corresponding component in the second URN.

## Containment (suggested function names: `>` and `<`)

For two CTS URNs, `u1` and `u2`:


1. `u1.passageComponent` *contains* `u2.passageComponent` IFF every element of `u2.passageComponent` has the same value as the corresponding  element of `u1.passageComponent`.
2. `u1.workComponent` *contains* `u2.workComponent` IFF every element of `u2.workComponent` has the same value as the corresponding  element of `u1.workComponent`.
3.  `u1` *contains* `u1` IFF `u1.passageComponent` *contains* `u2.passageComponent` AND `u1.workComponent` *contains* `u2.workComponent`.


## Similarity (the `~~` function)

`u1.workComponent ~~ u2.workComponent` if:
- `u1.workComponent` *contains*  `u2.workComponent` OR
- `u2.workComponent` *contains*  `u1.workComponent`


`u1.passageComponent ~~ u2.passageComponent` if:
- `u1.passageComponent` *contains*  `u2.passageComponent` OR
- `u2.passageComponent` *contains*  `u1.passageComponent`


`u1 ~~ u2` IFF `u1.passageComponent ~~ u2.passageComponent`  AND `u1.workComponent ~~ u2.workComponent`

Note that the similarity operation is commutative:  `(u1 ~~ u2) == (u2 ~~ u1)`.
