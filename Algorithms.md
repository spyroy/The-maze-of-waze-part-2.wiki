# Algo
![](https://github.com/spyroy/mtg2/blob/master/images/download%203.png)
### this project has the following algorithms:
### isConnected - returns true if and only if there is a path between all of the nodes, meaning you can reach from one node to all the others. also returns true if the graph is empty!
### shortestPathDist - gives the "time" that takes to travel between one node to the given destination, this algorithm uses dijkstra algorithm to find the fastest path between two nodes. returns - 0 if the destination is the node itself!
### shortestPath - gives the "path" between two nodes, uses the above function, and also uses dijkstra algorithm, returns the key of the node itself if the destination is the node itself!
### TSP - also known as the travel salesman problem, in this project you required to give several nodes to "travel" between and the function will return a path that contains all that nodes (not always give the optimal way), can travel in specific node several times.
### copy - will copy all content of one graph to another. 
[taken from Ex2 (maze of waze) - https://github.com/spyroy/mtg2]
### in this project we used the shortestPath algorithm to do the automatic mode, the algorithm is just take the second element in the array that the shortestPath algorithm returns.
