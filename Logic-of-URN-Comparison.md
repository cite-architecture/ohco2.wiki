#   CTS URNs

For CTS URNs, the logic of URN comparison is determined by the comparison of the two independent hierarchical components identifying work and passage.  The comparison of each component inolves comparing each hierarchical element in the component for the first URN to the corresponding component in the second URN.

## Containment

For two CTS URNs, `u1` and `u2`:


1. `u1.passageComponent` *contains* `u2.passageComponent` IFF every element of `u2.passageComponent` has the same value as the corresponding  element of `u1.passageComponent`.
2. `u1.workComponent` *contains* `u2.workComponent` IFF every element of `u2.workComponent` has the same value as the corresponding  element of `u1.workComponent`.
3.  `u1` *contains* `u1` IFF `u1.passageComponent` *contains* `u2.passageComponent` and `u1.workComponent` *contains* `u2.workComponent`.
