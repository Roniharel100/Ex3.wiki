_**Welcome to OPP_Ex3_Python wiki!**_

**_DiGraph.py_**

this class purpose is to present directed weighted graph that contains several nodes with edges between them. In this class we used 3 hashMaps:
nodesMap- basic hashMap for all the nodes in the graph.
outMap- hashMap in HashMap that represent the nodes that getting out from one node. 
inMap- hashMap in HashMap that represent the nodes that getting in to the node.
 We can see that the class contains following functions: 
adding and removing a node, adding and removing an edge between two nodes, returning a collection of all the nodes in the graph, returning a collection of all the nodes on the graph, returning a collection of all the nodes that getting in to another node, returning a collection of all the nodes that getting out from another node , counts the number of changes in the graph, counts the nodes number, counts the edges number.
 This is a graph class that contains inner classes called NodeData.
NodeData is a node class. this class purpose is to define a node in a graph. each node has key ,tag, and location.

**_GraphAlgo.py_**

This class goal is to implement a number of algorithms on a graph.
 I want to give a brief explanation of each algorithm ability:
 connected_component - Finds the Strongly Connected Components that specific node is a part of (This function uses the BFS algorithm).
connected_components- Finds all the Strongly Connected Components in the graph (This function uses the BFS algorithm).
shortest_Path -counts the length and create a nodes list of the shortest path between two given nodes.
return a list of nodes that represents the shortest path between two given nodes, and the distance number. (this function uses Dijkstra algorithm),
get_graph- return the graph.
save_to_json- saving a graph to a file. 
load_from_json- restoring the graph from the file (load).
plot- creates a visual graph. If the nodes have a location, this method draw them according to their pos. else, they will be placed randomly.
is an algorithm graph class that contains inner class called NodeAlgo. Each node has key, info, weight and NodeData father. This class was created in order we can save the father in Dijkstra algorithm.

_**Data Structures:**_

**HashMap:**

HashMap is a Data Structures that store keys and values. I choose to use hashMap because it can perform actions by o(1).

**Linked List:**

The LinkedList class is a collection which can contain many objects of the same type The list has a link to the first container and each container has a link to the next container in the list. To add an element to the list, the element is placed into a new container and that container is linked to one of the other containers in the list.

_**Algorithms:**_

**Dijkstra:**

This algorithm goes through the graph. It starts with the node he gets (the start node) and find for each node the shortest distance from the start. It used a priority queue in order to find the father to each node. It returns a hashmap of nodes that their fathers are update.

**BFS:**

BFS is a traversing algorithm. This algorithm traverses a graph in a breadth motion and uses a queue to remember to get the next node to start a search. This algorithm uses a queue in order to store the nodes and go over the graph. The algorithm get a node id, changes the nodes tags from 0 to 1, and in this way make a list of the nodes that connect to him strongly. 




