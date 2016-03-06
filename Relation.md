Relation connect 2 or more nodes. Relation is assigned by a pair:
* Relation label: a string from a limited list
* Relation number: an integer describing consecutive number of relations

List of relations labels:
* Internal
    * next - points to the next element in a sequence 
    * maps -> points from key to value in a map
    * interpretation -> points from interpreted vertex (or many verices) to its (their) [interpretation](https://github.com/Jan-Matusiewicz/iqsolver/wiki/Interpretations).
    * main-interpretation -> the interpretation which created virtual vertex
    * fact -> points from vertex (or many verices) to [fact](https://github.com/Jan-Matusiewicz/iqsolver/wiki/Facts) concerning it (them)
    * real-parent -> points from virtual vertex to its less virtual (or real when virtuality reaches 0) parent. 
* External
    * up, down, left, right, upleft, upright, downleft, downright - for relations between fields on a board (for example in chesss)
    * custom - probably if in input data there are some labeled relations (like superior, worker, spouse in data concerning people), then original labels will be mapped to consecutive relation numbers.
