


## Corpus operations

In development:  implementing identically named functions to create a new `Corpus` by filtering an existing `Corpus`.

In addition, the `ohco2` library must take account of [cases where a pair of CtsUrns with ranges for their passage components overlap each other](https://github.com/cite-architecture/ohco2/wiki/Logic-of-Passage-Comparison), and and neither fully contains the other.

## More information

For more information about comparing two passage references, see [this wiki page](https://github.com/cite-architecture/ohco2/wiki/Logic-of-Passage-Comparison).


The `xcite` library's wiki page has information on [Boolean operations comparing two CtsUrns](https://github.com/cite-architecture/xcite/wiki/CtsUrn-Algebra).  In the `ohco2` library, identically named functions on the `CitableNode` object apply the same algebra to the the CtsUrn component of citable nodes.
