Weighted Directed Graph:
The Pokemons game:

This project conation two main projects one is the Weighted Directed Graph, and the second one is The Pokemons game.
in the pokemons game project, I used different classes include classes from the Weighted Directed Graph project.
in these wiki pages, I will specify each of the projects, explain the functions I used,
 give examples that this project can be used for, and more.

Weighted Directed Graph:

the Weighted Directed Graph include in it a couple of classes
I will explain each class and its usability.

 NodeData:
this class represent a vertex in a graph, the NodeData implements from the node_data interface
*the node contains a unique key that represents his id
*a location the represent as an object of Geo_Location, an inner class in the NodeData,
 that holds the location of the node by a point with values of x,y,z.
*the node contains info that can be used to insert information about the specific node
*a tag used by the algorithms at the DWGraph_Algo class
* key conter that serlect an id for the node if the id was nor insert by the user to the constarctor of the node
*the node weight - can be used for functions

functions in the NodeData class:
*set and get functions for the location of the node
*set and get function for the information that the node contains
*set and get function for the tag of the node
*set and get function for the weight of the node

the NodeDate class contain an inner class Geo_Location
Geo_Location:
this class implements the geo_location interface
the Geo_Location have information on the values x,y,z
that can represent a coordinate at a 3-dimensional world
*This class has a distance function that calculates the distance between two locations by the values of x,y, and z.

 EdgeData:
this class represent an edge between to vertices in a graph, the EdgeData implements from the edge_data interface

*the edge class conation object that contains the id of the source vertex of the edge
* an object that contains the id of the destination vertex of the edge
* info that holds information about the specific edge
* Weight of the edge that represents the distance between the two vertices 
* tag of the edge that can be used by the algorithms at the DWGraph_Algo class

functions in the EdgeData class:
*set and set functions to the source vertex of the edge
*set and get functions to the destination vertex of the edge
*set and get functions to the information about the edge
*set and get functions to the tag of the edge
*set and get functions to the weight about the edge
  
DWGraph_DS:
this class represent a Weighted Directed Graph, the DWGraph_DS implements from the directed_weighted_graph interface

objects in the DWGraph_DS class:
* collection of node_data that represents the vertices in the graph.
I chose this collection to be a hashmap so it will be possible to reach any information about a vertex in the graph at O(1),
the key of the hashmap is the vertex id and the value is the vertex itself.
*mc which holds the number of changes that have been made in the graph
*Edge_count that represent the numb er of edges in the graph, I use a specific object for this purpose,
 so that will be possible to know the number of edges at the graph in O(1)
edges of the graph:
the edges of the graph are represented by two collection one that holds information about edges that go out from a specific node, and the second is a collection for edges going into a specific node
* collection of edges that go into the node in the graph, this collection is a hashmap inside of a hashmap, the main key is the id of the source node and the value is another hashmap that contains all the edges going in this node, the inner hashmap key id the id of the destination node of the specific edge
* collection of edges that go out from a node in the graph, this collection is a hashmap inside of a hashmap, the main key is the id of the source node and the value is another hashmap that contains all the edges going out from this node, the inner hashmap key id the id of the source node of the specific edge

functions in the DWGraph_DS class:
* get a vertex from the graph by the vertex id, if there is no such a vertex return null
*get an edge from the graph by the edge source vertex id and the destination vertex id, if there is no such an edge return null
*add a new node to the graph; if this node id already exists do not add the node
* connect - connect between two vertices in the graph only if the two of the vertices are in the graph, by the id of the source vertex and the id of the destination vertex. 
if the edge already exists do nothing, if inserted exists edge with a different weight the function just change the edge weight
* getV this function returns a collection of all of the vertices in the graph, this function operates at O(1).
 that because the collection used in the graph to hold the vertices is a hashmap.
*getE - this function returns the collection of edges that goes out from the vertex id that the function gets.
the function operates at O(1) because the information about the edges in the graph kept in a hashmap inside of a hashmap.
*remove node- this function removes a vertex from the graph if the vertex exists in the graph, the function also delete all of the edges that are going out from the vertex, and all of the edges that go into that vertex
*remove edge - this function removes an edge between two vertices in the graph, remove the edge only if the two vertices and the edge exists in the graph.
*node size - return the number of vertices in the graph, operates at O(1) because it returns the size of the collection of the vertices.
*edge size- return the number of the edges in the graph, operate at O(1) that is because the function use the object edge counter that count the number of edges.
*get MC- return the number of changes in the graph at O(1) ,the function use the MC counter to return the number of changes.
*equals - return true or false if the object of type graph that the function gets is equal to the current graph. 
copare the number of vertices , edges, and check if all of the vertices are similar , and if the edges are equal.

 DWGraph_Algo:
this class represent a algorithems that opreates on a Weighted Directed Graph , the  DWGraph_Algo implements from the  dw_graph_algorithms interface.

objects in the  DWGraph_Algo class:
*Graph1 - is a Weighted Directed Graph that the calss oparetes on.

functions in the DWGraph_Algo class:
*init - initiate a grpah , by the graph the function gets
*get graph - return rhe current graph that the algorithems operate on 
* copy - return a deep copy of the graph by copying all the nodes and the edges that goes out from each node.
*is connected - this function return true or false if the graph is connected or not, return true only if from any vertex in the graph it can be reached to any other vertex.
doing so by first chose a vertex and from the graph and use an inner function path_to_all,
 that return true if it can be reached from this vertex to all of the verteices in thr graph.
if the inner function return true that cretae a copy of the graph withe the same vertices but all of the edges go to the opeset wa, doing so with the inner function copy_backward.
than check if the new grah is connected with the same vertex , if so return true. else false.
*shortest Path Dist - return the shortest path from a vertex in the graph to a seconed vertex.
return the distance only if there is a valid path from one vertex to the seconed and only if the vertex are in the graph, if not return -1. calculate the path by an inner function shortestPath
*




