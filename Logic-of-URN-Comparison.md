


## Corpus operations

A `CtsUrn` can be applied to a `Corpus` to create a new `Corpus`.  Both the passage hierarchy and the work hierarchy of the given URN are compared to each node in the source corpus: related nodes are retained in the resulting new corpus.  There are three forms of relation between a `CtsUrn` and a `Corpus`: the `ocho2` library has a corresponding function for each relation listed here.



-   URN similarity (`~~`)
-   URN containment (`>=`)
-   URN exclusion (`><`)



## More information


The `xcite` library's wiki page has information on [Boolean operations comparing two CtsUrns](https://github.com/cite-architecture/xcite/wiki/CtsUrn-Algebra), including more precise definitions of the terms "similarity," "containment" and "exclusion".  In the `ohco2` library, identically named functions on the `CitableNode` object apply the same algebra to the the CtsUrn component of citable nodes.

For more information about comparing two passage references, see [this wiki page](https://github.com/cite-architecture/ohco2/wiki/Logic-of-Passage-Comparison).
