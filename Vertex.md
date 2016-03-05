Every vertex is one of the following kind
* Scalar which following attributes 
    * type - simply a Java type. May be String, Integer, Double but third-part classes representing more complex entities like matrix, image or sound could also be used. See also list of special internal scalar types.
    * value - value of the type. May be null if this is a variable node
    * variableName - name of variable if this is a variable scalar node 
* Complex