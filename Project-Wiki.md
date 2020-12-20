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
*remove node- this function remove a node from the graph if the node 





