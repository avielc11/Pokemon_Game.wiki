the class WGraph_DS has one constructor and present the information of a directed_weighted_graph type
	1) new Graph_DS.
the WGraph_DS has:
*		edgeSize - int - can get.
*		nodeSize - int - can get.
*		change - int - can get.
*		nodes - hashmap<integer,node_data> - save all the node inside the graph - can get as a collection by use the function getV().
*		ribs - hashmap<integer,connection> - save all the rib that in the graph - can get all the edge_data as a collection by use the function getE().
also has the option to ask if two nodes are connected and get the wieght of the edge between them. connecet between two nodes with direction or disconnect,
get all the information about node in the graph ,to add and delete nodes ,and has the information 
about the edge ,nodes sizes, and how much changes was made in the graph.
1. first check that the node who has the key - node_id - is different from null. if true than go over the collection 
of the node and create a list that get the info of the node from the graph and the key and the tag (present the weight) from the getNi function.
return the nodes that has connect to this current node.
the info we get from the graph is to see if it not has been changed.