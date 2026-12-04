# Important Questions

## Characteristics of Dynamic Programming and Difference Between Dynamic Programming and Greedy Approach?
**Ans.**   
### Dynamic Programming:
- Dynamic Programming is an algorithm technique in which a big problem is divided into smaller subproblems. The results of smaller problems are stored and reused to avoid solving the same problem again and again.

**Examples:**
- 0/1 Knapsack Problem
- Fibonacci Series
- Matrix Chain Multiplication
- Longest Common Subsequence (LCS)
- Floyd-Warshall Algorithm

### Characteristics of Dynamic Programming

**1. Breaking into smaller problems:** A big problem is divided into smaller problems to make it easier to solve.  
**2. Overlapping Subproblems:** The same smaller problems may occur again and again.  
**3. Storing Results:** It stores the results of solved problems in an array or table.  
**4. Avoids Repeated Work:** It uses stored results instead of calculating them again.  
**5. Optimal Solution:** It finds the best possible solution when the problem is correctly formulated.  
**6. Two Approaches:** It can be implemented using:  
- Memoization (Top-Down Approach).
- Tabulation (Bottom-Up Approach).


### Greedy Approach:
- Greedy Approach is an algorithm design technique in which we select the best possible option at each step to get the final solution.
- It makes decisions based on the current situation without considering all future possibilities. Once a decision is made, it is generally not changed.

**Examples:**
- Dijkstra's Algorithm
- Prim's Algorithm
- Kruskal's Algorithm
- Fractional Knapsack Problem
- Huffman Coding

### Characteristics of Greedy Approach
**1. Greedy Choice:** It always selects the best available option at each step.  
**2. Local Optimal Choice:** It makes the best decision for the current situation without considering the complete problem.  
**3. No Backtracking:** Once a decision is made, it generally does not change or go back to previous decisions.  
**4. Step-by-Step Solution:** It builds the final solution one step at a time.  
**5. Simple and Fast:** Greedy algorithms are generally easy to understand and take less execution time.  
**6. Optimal Solution:** It gives the best overall solution when the problem satisfies the greedy-choice property and optimal substructure.  
**7. Feasible Solution:** At every step, it selects an option that follows the given problem's conditions.  


### Difference Between Dynamic Programming and Greedy Approach

|S.No. | Dynamic Programming |	Greedy Approach |
|------|---------------------|------------------|
| 1. | It divides a big problem into smaller problems.	| It solves a problem by making the best choice at each step. |
| 2. | It considers different possible choices.	| It selects the best immediate choice. | 
| 3. | It stores previous results.	| It generally does not store previous results. | 
| 4. | It avoids repeated calculations.	| It does not usually focus on repeated subproblems. | 
| 5. | It may require more memory.	| It generally requires less memory. | 
| 6. | It can find the global optimal solution when correctly designed.	| It may or may not find the global optimal solution. | 
| 7. | It is generally more complex to implement.	| It is generally easier to implement. | 
| 8. | Example: 0/1 Knapsack, LCS.	| Example: Fractional Knapsack, Prim's, Kruskal's. | 


## Breadth First Search (BFS) Technique?

- Breadth First Search (BFS) is a graph traversal technique used to visit all the vertices of a graph.
- In BFS, we start from a source vertex and visit all its **adjacent (neighbouring) vertices first**, then move to the next level of vertices.
- BFS uses a **Queue (FIFO – First In First Out)** data structure.

### Characteristics of BFS
1. It visits vertices level by level.
2. It uses a Queue data structure.
3. It starts from a selected source vertex.
4. It visits all adjacent vertices before moving to the next level.
5. It uses a visited array to avoid visiting the same vertex again.
6. It can find the shortest path in an unweighted graph.

### Time and Space Complexity
Let:
- V = Number of vertices.
- E = Number of edges.

|Complexity |	Value|
|-----------|------|
|Time Complexity (Adjacency List)	| `O(V+E)` |
|Time Complexity (Adjacency Matrix)	| `O(V^2)` |
|Space Complexity	| `O(V)` |

## Depth First Search (DFS) Technique

- Depth First Search (DFS) is a graph traversal technique used to visit all the vertices of a graph.
- In DFS, we start from a source vertex and go as deep as possible along one path before backtracking to visit other unvisited vertices.
- DFS uses a **Stack (LIFO – Last In First Out)** data structure. It can also be implemented using recursion.

### Characteristics of DFS
1. It visits vertices by going as deep as possible.
2. It uses a Stack data structure.
3. It starts from a selected source vertex.
4. It uses backtracking when no unvisited adjacent vertex is available.
5. It uses a visited array to avoid visiting the same vertex again.
6. It can be implemented using recursion or an explicit stack.

### Time and Space Complexity
Let:
- V = Number of vertices.
- E = Number of edges.

|Complexity |	Value|
|-----------|------|
|Time Complexity (Adjacency List)	| `O(V+E)` |
|Time Complexity (Adjacency Matrix)	| `O(V^2)` |
|Space Complexity	| `O(V)` |


### Difference Between BFS and DFS

| BFS	| DFS | 
|-----|-----|
| Breadth First Search	| Depth First Search | 
| Visits vertices level by level.	| Visits vertices depth by depth.  | 
| Uses Queue (FIFO).	| Uses Stack (LIFO). | 
| Finds shortest path in an unweighted graph.	| Detecting cycles in a graph. | 
| Uses more memory in some wide graphs.	| Uses more memory in some deep graphs. | 
| Uses level-wise traversal.	| Uses backtracking. | 


## Dijkstra's Algorithm – Single Source Shortest Path Problem

Dijkstra's algorithm is a **Greedy Algorithm** used to find the shortest path from a single source vertex to all other vertices in a weighted graph.
- It works on directed and undirected graphs.
- It supports positive edge weights and zero-weight edges.
- It does not work correctly with negative edge weights.
- It finds the minimum distance from the source vertex to every other vertex.
- 
**Example:** Finding the shortest distance from one city to all other cities in a road network.

### Algorithm

**Input:**
- A weighted graph \(G=(V,E)\).
- A source vertex \(S\).

**Output:**
- Shortest distance from source vertex \(S\) to every other vertex.

```
    DIJKSTRA(G, source)
    
    Step-1: Start
    Step-2: Set distance of all vertices = INFINITY.
    Step-3: Set visited of all vertices = FALSE.
    
    Step-4: Set distance[source] = 0.
    
    Step-5:  Repeat V times:
    
          a. Find the unvisited vertex u
             having the smallest distance.
    
          b. Mark u as visited.
    
          c. For each adjacent vertex v of u:
    
                If v is not visited AND
                   distance[u] + weight(u,v) < distance[v]
    
                Then:
                   distance[v] = distance[u] + weight(u,v).
    
    Step-6:  Print the shortest distances.
    Step-7:  Stop.
```

## Floyd's Algorithm (All-Pairs Shortest Path)

- Floyd's Algorithm is a Dynamic Programming algorithm used to find the shortest distance between **every pair of vertices** in a weighted graph.
- It checks whether a shorter path exists between two vertices by using another vertex as an intermediate vertex.
- **Example:** Finding the shortest distance between all cities in a road network.

### Characteristics of Floyd's Algorithm
1. It is based on the Dynamic Programming approach.
2. It finds the shortest paths between all pairs of vertices.
3. It works with directed and undirected weighted graphs.
4. It supports negative edge weights but does not support negative weight cycles.
5. It uses an adjacency matrix to store distances.
6. It updates distances by considering intermediate vertices.

### Algorithm

```
FLOYD(W, n)

Step-1: Start

Step-2: Copy weight matrix W into distance matrix D.

Step-3: For k = 1 to n:

Step-4:     For i = 1 to n:

Step-5:         For j = 1 to n:

Step-6:             D[i][j] = MIN(D[i][j], D[i][k] + D[k][j])

Step-7: Print the final distance matrix D.

Step-8: Stop
```

**Explanation**
- k ➡ Intermediate vertex.
- i ➡ Source vertex.
- j ➡ Destination vertex.
- D[i][j] ➡ Current shortest distance from i to j.
- D[i][k] + D[k][j] ➡ Distance through intermediate vertex k.

**Time and Space Complexity**
- Time Complexity: `O(V^3)`
- Space Complexity: `O(V^2)`
