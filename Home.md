## Welcome to the Pokémon Game wiki!
![Pokemon Header](https://i.ibb.co/sPpVhDx/Webp-net-resizeimage.png)
# Project Overview:
The project is split into two parts, the first part is a an implementation of a weighted directed graph and path finding algorithms
and the second part is a "Pokémon Game" which uses the graph and algorithm to traverse and play the game.

### The First Part:
The first part of the project is located in the api folder which is located in the src folder.
The api folder contains the classes for the weighted directed graph. 
I choose to implement the Graph using 2 HashMaps:

     private HashMap<Integer, node_data> nodeMap;
     private HashMap<Integer, HashMap<node_data, edge_data>> edgesMap;

> nodeMap is used to store < node index , node_data > pairing

> and edgesMap is used to store < node index ,< neighbour node_data , connection Edge >>

The Graph is capable of preforming the following functions:
*     `public boolean isConnected()` 
> A function that checks if there is a valid path from each node to each other node in the graph.
*      `public directed_weighted_graph copy()`
> A function that computes a deep copy of the graph.
* `public double shortestPathDist(int src, int dest)`
> A function that finds the shortest path distance between 2 given nodes.
* `public List<node_data> shortestPath(int src, int dest)`
> A function that retrieves the path for 2 given nodes in List form
* `public boolean save(String file)`
  `public boolean load(String file)`
> A save and load functions in JSON form.

***

### The Second Part
consists of a "Pokémon game" made with Pokémon's and agents that try and collect the Pokémon's in order to gain points.

and a Login Menu

![Login Menu](https://i.ibb.co/bztcxNy/Webp-net-resizeimage-2.png)

![Pokemon Game Demo](https://i.ibb.co/wrZt80f/Webp-net-resizeimage-1.png)


### High Score Table

![High Score Table](https://i.ibb.co/P14jNPR/Webp-net-resizeimage.jpg)