Weighted Directed Graph:
The Pokemons game:

This project conation two main projects one is the Weighted Directed Graph, and the second one is The Pokemons game.
in the pokemons game project, I used different classes include classes from the Weighted Directed Graph project.
in these wiki pages, I will specified about each of the projects, explain the functions I used,
 give examples that this project can be used for, and more.

Weighted Directed Graph:

the Weighted Directed Graph include in it a couple of classes
i will explain each class and its usability.

 NodeData:
this class represent a vertex in a graph, the NodeData based on the node_data interface
the node contains a unique key that represents his id
a location the represent as an object of Geo_Location, an inner class in the NodeData,
 that holds the location of the node by a point with values of x,y,z.
the node conatins a info that can be used to insert information about the spucicfic node
a tag which used by the algorithems at the DWGraph_Algo class
 
functions in the NodeData class:
*set and get functions for the location of the node
*set and get function for the information that the node contains
*set and get function for the tag of te node

the NodeDate class contain an inner class Geo_Location
Geo_Location:
this class implements the geo_location inter face
the Geo_Location have information of the values x,y,z
that can represt a cordinate at a 3 dimensinal world
*this class have a distance function that calculate the distance between two loactions by the values of x,y and z.



