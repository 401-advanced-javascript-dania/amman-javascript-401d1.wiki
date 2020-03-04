**Graphs**
A graph is a non-linear data structure that can be looked at as a collection of vertices (or nodes) potentially connected by line segments named edges.

_Here is some common terminology used when working with Graphs:_

1. Vertex - A vertex, also called a “node”, is a data object that can have zero or more adjacent vertices.
1. Edge - An edge is a connection between two nodes.
1. Neighbor - The neighbors of a node are its adjacent nodes, i.e., are connected via an edge.
1. Degree - The degree of a vertex is the number of edges connected to that vertex.

**Directed vs Undirected**

_Undirected Graphs_
An Undirected Graph is a graph where each edge is undirected or bi-directional. This means that the undirected graph does not move in any direction.

_Directed Graphs (Digraph)_
A Directed Graph also called a Digraph is a graph where every edge is directed.

Unlike an undirected graph, a Digraph has direction. Each node is directed at another node with a specific requirement of what node should be referenced next.

Compare the visual below with the undirected graph above. Can you see the difference? The Digraph has arrows pointing to specific nodes.

**Complete vs Connected vs Disconnected**
There are many different types of graphs. This depends on how connected the graphs are to other node/vertices.

The three different types are completed, connected, and disconnected.

_Complete Graphs_
A complete graph is when all nodes are connected to all other nodes.

_Connected_
A connected graph is graph that has all of vertices/nodes have at least one edge.

_Disconnected_
A disconnected graph is a graph where some vertices may not have edges.

**Acyclic vs Cyclic**
In addition to undirected and directed graphs, we also have acyclic and cyclic graphs.

_Acyclic Graph_
An acyclic graph is a directed graph without cycles.

A cycle is when a node can be traversed through and potentially end up back at itself.

_Cyclic Graphs_
A Cyclic graph is a graph that has cycles.

A cycle is defined as a path of a positive length that starts and ends at the same vertex.