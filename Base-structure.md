Input data are imported as a kind of [hypergraph](https://en.wikipedia.org/wiki/Hypergraph) called latter graph. This structure is also used for the thoughts process. This graph contains of
* Vertices divided into
    * Simple (scalar) vertices. May either contain actual value or be a variable
    * Comlex vertices which don't have value on its own but contain another graph. A graph may be contained only in single vertex
* Edges which connect 2 or more vertices. This list of vertices is ordered and divided into 2 parts
    * "from" part with 1 or more vertices
    * "to" part with mostly 1 vertex. It is not yet decided if more vertices in the "to" part will be used.



