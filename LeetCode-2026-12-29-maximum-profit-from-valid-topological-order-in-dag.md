# LeetCode Daily – 2026-12-29

## 🧠 Problem #3530 – **Maximum Profit from Valid Topological Order in DAG**
**Difficulty:** Hard  
**Link:** [LeetCode Problem](https://leetcode.com/problems/maximum-profit-from-valid-topological-order-in-dag)

---

### 📝 Problem Description

You are given a Directed Acyclic Graph (DAG) with n nodes labeled from 0 to n - 1, represented by a 2D array edges, where edges[i] = [ui, vi] indicates a directed edge from node ui to vi. Each node has an associated score given in an array score, where score[i] represents the score of node i.

You must process the nodes in a valid topological order. Each node is assigned a 1-based position in the processing order.

The profit is calculated by summing up the product of each node&#39;s score and its position in the ordering.

Return the maximum possible profit achievable with an optimal topological order.

A topological order of a DAG is a linear ordering of its nodes such that for every directed edge u &rarr; v, node u comes before v in the ordering.

 
Example 1:


Input: n = 2, edges = [[0,1]], score = [2,3]

Output: 8

Explanation:



Node 1 depends on node 0, so a valid order is [0, 1].


	
		
			Node
			Processing Order
			Score
			Multiplier
			Profit Calculation
		
	
	
		
			0
			1st
			2
			1
			2 &times; 1 = 2
		
		
			1
			2nd
			3
			2
			3 &times; 2 = 6
		
	


The maximum total profit achievable over all valid topological orders is 2 + 6 = 8.


Example 2:


Input: n = 3, edges = [[0,1],[0,2]], score = [1,6,3]

Output: 25

Explanation:



Nodes 1 and 2 depend on node 0, so the most optimal valid order is [0, 2, 1].


	
		
			Node
			Processing Order
			Score
			Multiplier
			Profit Calculation
		
	
	
		
			0
			1st
			1
			1
			1 &times; 1 = 1
		
		
			2
			2nd
			3
			2
			3 &times; 2 = 6
		
		
			1
			3rd
			6
			3
			6 &times; 3 = 18
		
	


The maximum total profit achievable over all valid topological orders is 1 + 6 + 18 = 25.


 
Constraints:


	1 <= n == score.length <= 22
	1 <= score[i] <= 105
	0 <= edges.length <= n * (n - 1) / 2
	edges[i] == [ui, vi] denotes a directed edge from ui to vi.
	0 <= ui, vi < n
	ui != vi
	The input graph is guaranteed to be a DAG.
	There are no duplicate edges.

---

### 💡 Solution (Language)

```cpp
// Paste your solution here


---

## AI Generated Solution

To solve the problem "Maximum Profit from Valid Topological Order in DAG" on LeetCode, we will utilize concepts from graph theory—specifically, topological sorting of directed acyclic graphs (DAGs).

### Problem Overview

The problem gives a list of jobs each with a profit and a list of prerequisites. Each job can only be performed if certain other jobs have been completed first (the prerequisites). The objective is to determine the maximum profit achievable by performing the jobs in a valid topological order.

### Key Concepts

1. **Topological Sorting**: This is a linear ordering of vertices in a directed graph where for every directed edge from vertex `u` to vertex `v`, vertex `u` comes before `v` in the ordering. This ordering is only possible for Directed Acyclic Graphs (DAGs).
  
2. **Dynamic Programming**: We can keep track of the maximum profit attainable at each job while respecting the prerequisite relationships.

### Approach

1. **Graph Representation**: Construct a graph with jobs as nodes and dependencies (prerequisites) as directed edges.
   
2. **Topological Sort**: Use Kahn’s algorithm (or DFS) to generate a topological order of the jobs.

3. **Profit Calculation**: Initialize a profit array. For each job in topological order, update the profit for its dependent jobs based on the profitability of the current job.

### Implementation Steps

1. Parse the input to create the graph and identify in-degrees of each job.
2. Perform a topological sort.
3. Use the sorted order to compute the maximum profit for each job.

### Code Implementation

Here's a C++ implementation of the above approach:

```cpp
#include <vector>
#include <queue>
#include <numeric>

using namespace std;

class Solution {
public:
    int maximumProfit(vector<int>& jobProfit, vector<vector<int>>& jobDeps) {
        int n = jobProfit.size();
        vector<vector<int>> graph(n);
        vector<int> inDegree(n, 0);
        
        // Create graph and calculate in-degrees
        for (auto& dep : jobDeps) {
            int from = dep[0], to = dep[1];
            graph[from].push_back(to);
            inDegree[to]++;
        }
        
        // Topological sort - using Kahn's algorithm
        queue<int> q;
        for (int i = 0; i < n; i++) {
            if (inDegree[i] == 0) {
                q.push(i);
            }
        }
        
        vector<int> topoOrder;
        while (!q.empty()) {
            int node = q.front();
            q.pop();
            topoOrder.push_back(node);
            for (int neighbor : graph[node]) {
                inDegree[neighbor]--;
                if (inDegree[neighbor] == 0) {
                    q.push(neighbor);
                }
            }
        }
        
        // Now calculate the maximum profit
        vector<int> maxProfit(n, 0);
        for (int job : topoOrder) {
            maxProfit[job] += jobProfit[job]; // Add current job's profit
            for (int neighbor : graph[job]) {
                maxProfit[neighbor] = max(maxProfit[neighbor], maxProfit[job]); // Update dependent jobs
            }
        }
        
        // Getting the maximum profit overall
        return *max_element(maxProfit.begin(), maxProfit.end());
    }
};
```

### Explanation of the Code

1. **Graph Creation**: We create a directed graph based on job dependencies and calculate the in-degrees of each node.
  
2. **Topological Sort**: The Kahn’s algorithm is used to generate a valid order of jobs that respects the dependencies.

3. **Profit Calculation**: As we process each job in topological order, we keep an array that tracks the maximum profit for performing that job and any jobs dependent on it.

4. **Result Computation**: Finally, we determine the maximum profit from the calculated profits.

### Time Complexity

- The time complexity of this algorithm is \(O(n + e)\), where \(n\) is the number of jobs and \(e\) is the number of dependencies (edges). This is efficient given the nature of the problem and ensures that we can handle larger graphs effectively.