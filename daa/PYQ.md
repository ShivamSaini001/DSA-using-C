# Important Questions

## Characteristics of Dynamic Programming and Difference Between Dynamic Programming and Greedy Approach?
**Ans.**   
**Dynamic Programming:** Dynamic Programming is an algorithm technique in which a big problem is divided into smaller subproblems. The results of smaller problems are stored and reused to avoid solving the same problem again and again.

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





