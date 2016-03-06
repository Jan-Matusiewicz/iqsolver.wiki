Every vertex is one of the following kind
* Scalar which following attributes 
    * type - simply a Java type. May be String, Integer, Double but third-part classes representing more complex entities like matrix, image or sound could also be used. See also list of special internal scalar types.
    * value - value of the type. May be null if this is a variable node
* Complex - it contains an internal graph. May be one of the following kind:
    * general
    * sequence/tuple 
    * map
* Variable with the following attributes
    * type - the same as type in scalar vertex OR special types for complex vertex OR object type indicating that the type is not specified
    * name of variable. Could be integer as names will be automatically assigned

Class hierarchy:
Vertex->SimpleVertex
Vertex->ComplexVertex->SequenceVertex->MapVertex
Vertex->VariableVertex

Each vertex regardless of time has the following attributes:
* virtuality - integer - 0 for real vertices (loaded from input data), interpretations, facts. 
* graph it belongs to
* incoming and outgoing relations