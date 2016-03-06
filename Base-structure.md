Input data are imported as a kind of [hypergraph](https://en.wikipedia.org/wiki/Hypergraph) called latter graph. This structure is also used for the thoughts process. This graph contains of
* [Vertices](https://github.com/Jan-Matusiewicz/iqsolver/wiki/Vertex) divided into
    * Simple (scalar) vertices. Their attributes are type (Java type) and acrual value
    * Comlex vertices which don't have value on its own but contain another graph. A graph may be contained only in one complex vertex
    * Variable vertices. Their attributes are type and name of variable. 

* Edges (called [relations](https://github.com/Jan-Matusiewicz/iqsolver/wiki/Relation/_edit)) which connect 2 or more vertices. This list of vertices is ordered and divided into 2 parts
    * "from" part with 1 or more vertices
    * "to" part with mostly 1 vertex. It is not yet decided if more vertices in the "to" part will be used.



