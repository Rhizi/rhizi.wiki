# Purpose

This proposal deals with how to represent the final 2d layout of a given document graph in the database.

# Advantages
- Faster initial page load
- Identical view for different users made possible
 - Can augment this later with user specific views

# Summary

For every node in the graph, we store another node of a specific type "View" with an identical id attribute.

Client will do a usual request for the document, getting these nodes as well (so 2N nodes for N regular nodes). O(N) passing on the nodes gives it the location.

Every node can contain minimally:
- x attribute
- y attribute

Additional data can be figured out later

Links can be similarly augmented since nodes and links share an id space.

# Alternatives
## ViewDoc node
If a node per node is too expensive, use a single node with a id:{x:, y:} attribute, or even just a data attribute with a custom format.