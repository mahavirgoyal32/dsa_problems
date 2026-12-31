# LeetCode Daily – 2026-12-31

## 🧠 Problem #1791 – **Find Center of Star Graph**
**Difficulty:** Easy  
**Link:** [LeetCode Problem](https://leetcode.com/problems/find-center-of-star-graph)

---

### 📝 Problem Description

There is an undirected star graph consisting of n nodes labeled from 1 to n. A star graph is a graph where there is one center node and exactly n - 1 edges that connect the center node with every other node.

You are given a 2D integer array edges where each edges[i] = [ui, vi] indicates that there is an edge between the nodes ui and vi. Return the center of the given star graph.

 
Example 1:


Input: edges = [[1,2],[2,3],[4,2]]
Output: 2
Explanation: As shown in the figure above, node 2 is connected to every other node, so 2 is the center.


Example 2:


Input: edges = [[1,2],[5,1],[1,3],[1,4]]
Output: 1


 
Constraints:


	3 <= n <= 105
	edges.length == n - 1
	edges[i].length == 2
	1 <= ui, vi <= n
	ui != vi
	The given edges represent a valid star graph.

---

### 💡 Solution (Language)

```cpp
// Paste your solution here


---

## AI Generated Solution

Certainly! The problem "Find Center of Star Graph" requires us to find the center node of a star graph. A star graph is a special type of tree where one central node is directly connected to all other nodes, which only connect to the center. 

### Problem Explanation
In this problem, you are given an undirected graph represented as a list of edges. Each edge connects two nodes, and you need to find the center node that is connected to all other nodes. Since it's a star graph, there will always be one node that connects directly to all other nodes.

### Key Observations
1. In a star graph, the center node will have a degree equal to `n-1`, where `n` is the total number of nodes.
2. Each edge connects one node to another, so to find the center, we just need to look at the nodes that appear most frequently in the edge list.

### Approach
1. Simply read the edges of the graph.
2. Count occurrences of each node using a map or by simply checking neighbors of both endpoints of the edges.
3. The node that appears in the most edges (or directly connects to the greatest number of other nodes) is the center.

### C++ Code
Here’s the C++ solution implementing the above approach:

```cpp
#include <vector>
#include <unordered_map>
using namespace std;

class Solution {
public:
    int findCenter(vector<vector<int>>& edges) {
        // Since it's guaranteed that the input is a star graph,
        // we can check the first two edges to find the center
        // We know the center can be found by examining the first two edges.
        int node1 = edges[0][0];
        int node2 = edges[0][1];
        
        // The center will be either node1 or node2.
        // Check the next edge to confirm the center.
        if (edges[1][0] == node1 || edges[1][1] == node1) {
            return node1;
        }
        return node2; // Otherwise, it must be node2.
    }
};
```

### Explanation of the Code:
1. **Input Processing**: We take the edges as a vector of pairs.
2. **Checking the First Two Edges**: We take the first edge and extract two nodes: `node1` and `node2`.
3. **Determining the Center**:
   - We then check the second edge to see if either `node1` or `node2` appears in it.
   - The node that appears in the second edge is guaranteed to be the center because:
     - If `node1` is in the second edge, then it is connected to the other node of the second edge, confirming it is the center.
     - If `node2` is found in the second edge, it works in the same way.
4. **Return the Result**: We return the identified center node.

### Complexity
- **Time Complexity**: O(1), since we are only looking at two edges regardless of the number of nodes.
- **Space Complexity**: O(1), as we are using a fixed amount of space.

This solution leverages the unique structure of star graphs for a straightforward and efficient solution!