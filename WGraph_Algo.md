the class WGraph_Algo  has object type graph and can return the question what the weight between two nodes if there is
any, what the path between them and if there is a valid path between all the nodes.
also can save the information about the current WGraph_DS to file and get infomation about WGraph_DS and build new one.  

explain about bfs -
the function add the key of the node that has been seen to the list and craete Point with the weight from node(src) untils the current node. the wight represent the sum of all the wieght of the nodes go through between node(src) to this current node. after create the Point add it to the hashmap - map.
this functionrun in O(n) at the worst case - all the node can see only one time because the map save their key.
in the best case O(1) - if the given number are equals then return 0 or only node(src) = node(dest). if the node(src) or the node(dest) not in the graph return null or -1.

1.   isConnected - check if there is a valid path from one node to the rest of the nodes in this graph. in this function i use at the hashmap called "in" that remember all the node that has been seen. at the end check if the hashmap size is equals to the number of the node.
first if there is only one node in the graph return true beause no need for any connection.
build new linkedlist called "moves" that go over all the node that connected. the first node - call it temporary - FIRST (no matter who)and add it to "moves". than go over with a loop on all his nieghbor, if the sum of the neighbor is '0' return false. else if "in" does not contains the key of the neighbor add it to "moves" and "in". than poll the first one in the line (type queue) and do the same thing. after "moves" see all the nodes that has valid path to FIRST than get out of the loop. 
if "in" size equal to the number of the node in the graph return true else return false.
if true than it mean each node connect to another node.

2.   shortestPathDist - get two numbers , first check if there is a nodes with the key src and dest in the graph. if there is than send to the function "bfs" that return a hashmap of Point. check if the hashmap contains a key that equal to the dest key. if true than return the weight of the weight this key is connect to. 
if the hashmap not cotains than it mean there is no such path from node(src) to node(dest) 	

3.   shortestPath -  get two numbers , first check if there isa nodes with the key src and dest in the graph. if there is than send to the function "bfs" that return a hashmap of Point. check if the hashmap contains a key that equal to the dest key. if true than return the weight of the weight this key is connect to. 
if the hashmap not cotains than it mean there is no such path from node(src) to node(dest) 
add new HashMap - "map" = function bfs.
add new linkedlist - "qtemp". (contain nodes). 
first add the node(dest)go with a loop -  to "qtemp" and then get the key of the prev of the Point create get the information about the node that atach to to the key, in the graph, and add it to "qtemp". return qtemp.

4.   save - take the information from the file and make them by jason in the graph 

5.   load - take the information from the file and make them by jason in the graph
