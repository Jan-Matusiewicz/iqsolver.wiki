Relation connect 2 or more nodes. Relation is assigned by a pair:
* Relation label: a string from a limited list
* Relation number: an integer describing consecutive number of relations

List of relations labels:
* Internal
    * next - points to the next element in a sequence 
    * maps -> points from key to value in a map
* External
    * up, down, left, right, upleft, upright, downleft, downright - for relations between fields on a board (for example in chesss)
    * custom - probably if in input data there are some labeled relations (like superior, worker, spouse in data relating people), then original labels will be mapped to consecutive relation numbers.
