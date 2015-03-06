= Purpose =

This proposal deals with how to represent the final 2d layout of a given document graph in the database.

= Summary =

For every node in the graph, we store another node of a specific type "View" with an identical id attribute.

Client will do a usual request for the document, getting these nodes as well (so 2N nodes for N regular nodes). O(N) passing on the nodes gives it the location.

Every node can contain minimally:
- x attribute
- y attribute

Additional data can be figured out later

Links can be similarly augmented since nodes and links share an id space.

