the class Connection has default constructors - only get key.
this class is part of the DWGraph_DS and present all the ribs that go to and go from the rib on the graph.
use in hasmap method - 
*		forward - save the edge that this key is the source node.
*		backwards - save the numbers (keys) this key is the destination node.
in all the function i use in hashmap function.
the Edges has: (all public)
*		addTo(int num , double w) - check if forward contains the given num. if true -> check if w=(to the weight between this key to num) if false -> set edge weight to w.
                                                                         if false -> create edge between this key to num with weight - w and add it to forward and put the edge in forward by atach it to num.
*		addFrom(int ni) - check if backwards contains the given ni. if false -> add to ni to backwards
*		getEdge(int dest) - search the edge in forward if forward contains edge that atach to the number -> return the edge.
*		removeNodeF(int node) - delete the edge atach to the given number
*		removeNodeB(int node) - delete the number atach to the given number
*		key - can get the key - public 