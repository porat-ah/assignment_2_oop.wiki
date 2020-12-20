<p align="center">
  <img width="300" height="350" src="http://2.bp.blogspot.com/-LekGNf68Zko/T9WN1KlL1gI/AAAAAAAACUk/oUtWKSVOzvA/s1600/pokemon.jpg">
</p>

# OOP Course Exercise 2: Directed-weighted graph & Pseudo-AI pokemon catching game. 
The following project represents a pseudo-AI for a vehicle routing problem.
The project is built from two parts :

1. Directed-weighted graph data structure, which uses Hash-map data structure to achieve O(1)  complexity for searching and inputting specific nodes.

2. A game which is basically a vehicle routing problem. The use is choosing which level he wants to check ( 1 to 23 ), hits the ENTER button, and then gets the JSON file from the game server which contains all the relevant data about the graph like the number of node, number of edges, data of all the connections in the graph including each edge weight and distance,  number of pokemon, number of allowed agents and the location, direction and weight of the pokemon at the beginning of the game. 
The main idea of the game is simple, in 1 minute all the received agents should be located and moved around the graph by the allowed directions of each edge and collect as many pokemon as possible, using the lowest number of moves as possible. 
All the game process is represented in the screen using JFrame extending GUI.

3. JUNIT tests, to test (:drum:) the correctness of the build.

## Directed-weighted graph data structure.
The graph is implementing several interfaces like directed_weighted_graph , dw_graph_algorithms , edge_data , edge_location , geo_location . 
The basic implementation of the graph is classic through using the Hash-map data structure to achieve O(1) complexity for searching and inputting specific nodes.
The Algorithm class is implementing very known algorithms like Dijkstra, DFS, and SCC algorithm mainly based on Tarjan's strongly connected components algorithm plus all the required by the interface algorithms like saving and loading the graph as a JSON file and a hard copying algorithm.
More info you can find in the project's wiki. 

## The pokemon catching game.
A game that is basically a vehicle routing problem. The use is choosing which level he wants to check ( 1 to 23 ), hits the ENTER button, and then gets the JSON file from the game server which contains all the relevant data about the graph like the number of node, number of edges, data of all the connections in the graph including each edge weight and distance,  number of pokemon, number of allowed agents and the location, direction and weight of the pokemon at the beginning of the game. 
The main idea of the game is simple, in 1 minute all the received agents should be located and moved around the graph by the allowed directions of each edge and collect as many pokemon as possible, using the lowest number of moves as possible. 
All the game process is represented in the screen using JFrame extending GUI.
More info you can find in the project's wiki. 


 
# Downloading and running.
## Linux 

Please make sure that your JRE is 14 or higher, if not simply install it by following the instructions in the following link: https://linuxhint.com/install_jdk_14_ubuntu/.

1) Open the terminal by pressing simultaneously ctrl+alt+t.
2) Copy the following to the terminal :

```
git clone https://github.com/porat-ah/assignment_2_oop.git 

```
3) Enter the project file using your terminal command line :
```
cd assignment_2_oop

```
4) Run the JAR file using your terminal command line :
```
 java -jar Ex2.jar <YOUR ID NUMBER HERE WITHOUT THE BRACKETS> <LEVEL NUMBER YOU WANT TO RUN  [1-23] WITHOUT THE BRACKETS>

```
5) Enjoy!

## Windows

Please make sure that your JRE is 14 or higher, if not simply install it by following the instructions in the following link: https://java.tutorials24x7.com/blog/how-to-install-java-14-on-windows.

1) Open your command prompt (CMD).
2) Copy the following to the CMD :

```
git clone https://github.com/porat-ah/assignment_2_oop.git 

```
3) Enter the project file using your CMD command line :
```
cd assignment_2_oop

```
4) Run the JAR file using your CMD command line:
```
 java -jar Ex2.jar <YOUR ID NUMBER HERE WITHOUT THE BRACKETS> <LEVEL NUMBER YOU WANT TO RUN  [1-23] WITHOUT THE BRACKETS>

```
5) Enjoy!

# Contained Classes Detalization :

## Node

### Parameters :

1.**int key** - Each node specific key.

2.**Location location** - Coordinate the location of each node on the graph.

3.**double weight** - Weight of each node .

4.**String info** - Info parameter for algorithmic marking purposes. 

5.**int tag** - Tag parameter for algorithmic marking purposes. 

6.**node_data parent** - Parent parameter for algorithmic marking purposes. 

### Methods:

* **Node(int key)** - Constructor.
* **node_data getParent()** - Sets this node's parent parameter to the given node_info type value .
* **setParent(node_data newUpdatedParnet)** - Sets this node's parent parameter to the given node_info type value .
* **int getKey()** - Returns the key of this specific node .
* **geo_location getLocation()** - Returns the location of this node, if none return null.
* **void setLocation(geo_location p)** - Allows changing this node's location.
* **double getWeight()** - Returns the weight associated with this node.
* **setWeight(double w)** -Allows changing this node's weight.**
* **String getInfo()** - Returns the remark (meta data) associated with this node.
* **void setInfo(String s)** - Allows changing the remark (metadata) associated with this node.
* **getTag()** - Temporal data (aka color: e,g, white, gray, black) which can be used be algorithms .
* **setTag(int t)** - Allows setting the "tag" value for temporal marking a node - a common practice for marking by algorithms.
* **boolean equals(Object o)** - Checks if the inputted Object is a node and if it equal to this node.
* **String toString()** -Returns a string that contains all the data regarding this node.

## Edge

### Parameters :
1.**Node src** - Node from which this edge is going.

2.**Node dest** - Node to which this edge is going.

3.**String info**- Info parameter, used in algorithms for marking purposes.

4.**double weight** - Weight of this specific edge.

5.**int tag** - Tag parameter, used in algorithms for marking purposes.

### Methods:
* **int getSrc()** - The id of the source node of this edge.
* **getDest()** -The id of the destination node of this edge.
* **getWeight()** -Returns the weight of this edge (positive value).
* **String getInfo()** - Returns the remark (meta data) associated with this edge.
* **void setInfo(String s)** -Allows changing the remark (metadata) associated with this edge.
* **int getTag()** - Temporal data (aka color: e,g, white, gray, black) which can be used be algorithms .
* **void setTag(int t)** - This method allows setting the "tag" value for temporal marking an edge - a common practice for marking by algorithms.
* **boolean equals(Object o)**- Checks if the inputted Object is a node and if it equal to this node.
* **int hashCode()** - Return the hashing of this edge .
* **String toString()** - Returns a string that contains all the data regarding this node.

## DWGraph_DS

### Parameters :

1.**HashMap<Integer, node_data> nodes** - Hash-map which contains all the nodes in the graph.

2.**HashMap<Integer, Node_buffer> nb_list** - Hash-map which contains all the buffered nodes for simplifying to edge recognition process .

3.**boolean transpose** - A boolean value that tells us if the graph is transposed or not. 

4.**int num_edge** - Number of edges in the graph . 

5.**int mc** - Number of changes that were performed on the graph.

### Methods:
* **public DWGraph_DS()** - Constructor .
* **Transpose()**- Perform a transposition operation on this graph (Used in DFS and SCC algorithms) .
* **getTranspose()** -Return True if the graph is transposed , Fasle otherwise . 
* **node_data getNode(int key)** - Return the node_data by the node_id, if there is no such no returns null.
* **boolean hasEdge(int src, int dest)** - Returns True if an edge exists between a node with key src and node with key dest, False otherwise. 
* **edge_data getEdge(int src, int dest)** - Returns the data of the edge (src,dest), null if none.
* **void addNode(node_data n)** - Adds a new node to the graph with the given node_data. Runs at O(1) time complexity . 
* **void connect(int src, int dest, double w)** - Connect an edge between node1 and node2, with an edge with weight bigger or equal to zero.
* **Collection<node_data> getV()** -This method return a pointer (shallow copy) for a Collection representing all the nodes in the graph.
* **Collection<edge_data> getE(int node_id)** - This method returns a pointer (shallow copy) for the collection representing all the edges getting out of the given node (all the edges starting (source) at the given node). Works at O(k) complexity, k being the collection size.
* **node_data removeNode(int key)** - Delete the node (with the given ID) from the graph - and removes all edges which start or end at this node.
* **edge_data removeEdge(int src, int dest)** - Delete the edge from the graph.
* **int nodeSize()** - Return the number of vertices (nodes) in the graph.
* **int edgeSize()** - Return the number of edges (undirected graph).
* **int getMC()** - Return the Mode Count - for testing changes in the graph.
* **String toString()** - Returns a string that contains all the data regarding this graph.
* **boolean equals(Object o)** - Checks if the inputted Object is a graph and if it equal to this graph.
* **boolean nodes_equals(HashMap<Integer, node_data> other, HashMap<Integer, Node_buffer> nb)** - Checks if the nodes and the edges in this graph are equal to the nodes and the edges in the other graph 
* **int hashCode()** - Return the hashing of this graph .

## Node_buffer

WDGraph_DS helping subclass.

### Parameters :

1.**pulic Node nodef** - Represends the node itself .

2.**public HashMap<Integer, Edge> edges** - Hash-map of the edges that this node has.

3.**public ArrayList<Integer> neighbors**- Hash-map of the nodes that this node is connected to .

### Methods:

* **Node_buffer(node_data node)** - Contructor.
* **boolean hasNi(int key)** - This function checks if the key is a neighbor of this node.
* **void addNi(node_data n2, double dis, boolean b)** - This function adds the given node as a neighbor to the list of neighbors.
* **edge_data removeNode(int key)** -This function removes the given node from the neighbors list.
* **void removeNi(int key)** -This method removes a node from the graph.
* **Integer[] getNi()** - Returns an array of all the node's neighbors node_ids.
* **Integer[] getnNi()** - Returns an array of all the node's neighbors.
* **int getKey()** - Returns the key (id) associated with this node.
* **String toString()** -
* **boolean equals(Object o)** - Checks if the inputted Object is a Node_buffer and if it equal to this Node_buffer.
* **boolean edges_equals(HashMap<Integer, Edge> other)** - Checks if the edges in one graph and the edges in this graph are equal.
* **boolean neighbors_equal(ArrayList<Integer> other)** -  Checks if the inputted list is equal to the collection of the keys that this node is connected to. 
* **int hashCode()** - Return the hashing of this Node_buffer. 

## DWGraph_Algo

### Parameters :
1. **directed_weighted_graph g** - The graph on whom we will perform all the algorithms.

### Methods:

* **DWGraph_Algo()** - Constructor method which initializes as new WGraph_DS object the directed_weighted_graph g parameter .
* **void init(directed_weighted_graph g)** - Method which makes the parameter this.g to point on the inputted graph g.
* **directed_weighted_graph getGraph()** - Method which returns a pointer to the this.g graph this class is working with .
* **directed_weighted_graph copy()** - Computes a deep copy of this weighted graph.
* **void copyNodes(directed_weighted_graph target)** - Method hard copy the nodes from the graph contained in this class to the given target graph.
* **node_data copyNode(node_data fromNode)** - Method hard copy the given node and returns it.
* **void copyEdges(directed_weighted_graph target)** - Method performs a copy of the edges contained in this class graph to the given graph.
* **boolean isConnected()** - Returns true if and only if (iff) there is a valid path from each node to each other node. NOTE: assume directional graph (all n*(n-1) ordered pairs).
* **void DFSFromNode(node_data src)** - Method which implements the DFS algorithm and returns the time on which the algorithm finished his job.
* **void defaultValuesForEachNode()** - Sets all the Tag's ,Info's and Parent parameters of each node to it's default value .
* **void defaultTagAndInfoForEachNode()** - Sets all the Tag's and Info's parameters of each node to it's default value .
** *void defaultTagForEachNode()** - Sets all the Tag parameters of each node to their default value .
* **void defaultInfoForEachNode()** -Sets all the Info parameters of each node to their default value .
* **void defaultWeightForEachNode()** - Sets all node's weight parameter to default value.
* **boolean someNodeWasNotSeenByTheDFSAlgorithm()** - A boolean method that checks if there are still some nodes left untouched after running the DFS algorithm the determine the connectivity of the graph.
* **HashMap<Integer, ArrayList<node_data>> findSCC()** - Finds all strongly connected components in the graph .
* **void SCC_DFS(Tarjan_Node at)** - DFS for finding SCC .
* **directed_weighted_graph dijkstraForAll(int _src)** - Performs dijkstra algorithm from a specific node for in-game purposes.
* **double shortestPathDist(int src, int dest)** -returns the length of the shortest path between src to dest, if no such path ,returns (-1). 
* **void setTheDistancesToInf()** - Helping method for Dijkstra(int src) method which adds new nodes to the algorithm queue dependently if its tag parameter is lower than the tag of parent summarized with the weight of the node between them and if the node is determined as valid by the previously produced BFS algorithm. Mainly exist to make Dijkstra(int src) method more readable.
* **void setParentOfEveryNodeInGraphToDefault()** - Helper method that it used after the Dijkstra algorithm to set all the parent parameters to default value null.
* **List<node_data> shortestPath(int src, int dest)** - Returns the the shortest path between src to dest- as an ordered List of nodes, if no such path, returns null.
* **boolean save(String file)** - Saves this weighted (directed) graph to the given file name - in JSON format.
* **boolean load(String file)** - This method load a graph to this graph algorithm. if the file was successfully loaded - the underlying graph of this class will be changed (to the loaded one), in case the. The graph was not loaded the original graph should remain "as is".


## DWGraph_Algo

### Parameters :
1. **directed_weighted_graph g** - The graph on whom we will perform all the algorithms.

### Methods:

* **DWGraph_Algo()** - Constructor method which initializes as new WGraph_DS object the directed_weighted_graph g parameter .
* **void init(directed_weighted_graph g)** - Method which makes the parameter this.g to point on the inputted graph g.
* **directed_weighted_graph getGraph()** - Method which returns a pointer to the this.g graph this class is working with .
* **directed_weighted_graph copy()** - Computes a deep copy of this weighted graph.
* **void copyNodes(directed_weighted_graph target)** - Method hard copy the nodes from the graph contained in this class to the given target graph.
* **node_data copyNode(node_data fromNode)** - Method hard copy the given node and returns it.
* **void copyEdges(directed_weighted_graph target)** - Method performs a copy of the edges contained in this class graph to the given graph.
* **boolean isConnected()** - Returns true if and only if (iff) there is a valid path from each node to each other node. NOTE: assume directional graph (all n*(n-1) ordered pairs).
* **void DFSFromNode(node_data src)** - Method which implements the DFS algorithm and returns the time on which the algorithm finished his job.
* **void defaultValuesForEachNode()** - Sets all the Tag's ,Info's and Parent parameters of each node to it's default value .
* **void defaultTagAndInfoForEachNode()** - Sets all the Tag's and Info's parameters of each node to it's default value .
** *void defaultTagForEachNode()** - Sets all the Tag parameters of each node to their default value .
* **void defaultInfoForEachNode()** -Sets all the Info parameters of each node to their default value .
* **void defaultWeightForEachNode()** - Sets all node's weight parameter to default value.
* **boolean someNodeWasNotSeenByTheDFSAlgorithm()** - A boolean method that checks if there are still some nodes left untouched after running the DFS algorithm the determine the connectivity of the graph.
* **HashMap<Integer, ArrayList<node_data>> findSCC()** - Finds all strongly connected components in the graph .
* **void SCC_DFS(Tarjan_Node at)** - DFS for finding SCC .
* **directed_weighted_graph dijkstraForAll(int _src)** - Performs dijkstra algorithm from a specific node for in-game purposes.
* **double shortestPathDist(int src, int dest)** -returns the length of the shortest path between src to dest, if no such path ,returns (-1). 
* **void setTheDistancesToInf()** - Helping method for Dijkstra(int src) method which adds new nodes to the algorithm queue dependently if its tag parameter is lower than the tag of parent summarized with the weight of the node between them and if the node is determined as valid by the previously produced BFS algorithm. Mainly exist to make Dijkstra(int src) method more readable.
* **void setParentOfEveryNodeInGraphToDefault()** - Helper method that it used after the Dijkstra algorithm to set all the parent parameters to default value null.
* **List<node_data> shortestPath(int src, int dest)** - Returns the the shortest path between src to dest- as an ordered List of nodes, if no such path, returns null.
* **boolean save(String file)** - Saves this weighted (directed) graph to the given file name - in JSON format.
* **boolean load(String file)** - This method load a graph to this graph algorithm. if the file was successfully loaded - the underlying graph of this class will be changed (to the loaded one), in case the. The graph was not loaded the original graph should remain "as is".

# The Pseudo-AI pokemon catching game:

1.**SCC** – this class represents a strongly connected component of the graph.

2.**Agent** – a wrapper design pattern for CL_Agent.

3.**CL_Agent** – this class represents an agent.

3.**Pokemon** – a wrapper design pattern for CL_pokemon.

4.**CL_pokemon** – this class represents a pokemon.

5.**Arena** – this is a multipurpose class for setting the game.

6.**MyFrame** – this class builds the main frame of the game.

7.**Input frame **– this class builds the input frame at the start.

8.**Output frame** – this class builds the frame that shows the results of the game.

## The Algorithm : 
***
The algorithm for moving the agents is inspired by a greedy algorithm.
we chose this algorithm because of its simplicity, his efficiency [O(n+m) (for every agent) when: n = the number of nodes | m = the number of targets]
and because he is easy to code.

## pseudo-code:
```
while the game is still running : 
     for every agent : 
     calculate the distance from his node to all other nodes.
     for every target:
          if this target isn't any other agent target:
               calculate his value by dividing his distance by his value.
     find the lowest value.
     calculate the shortest path from the agent node to the target. 
     set target as this agent target
```