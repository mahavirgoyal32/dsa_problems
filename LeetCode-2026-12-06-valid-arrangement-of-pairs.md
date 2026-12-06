# LeetCode Daily – 2026-12-06

## 🧠 Problem #2097 – **Valid Arrangement of Pairs**
**Difficulty:** Hard  
**Link:** [LeetCode Problem](https://leetcode.com/problems/valid-arrangement-of-pairs)

---

### 📝 Problem Description

You are given a 0-indexed 2D integer array pairs where pairs[i] = [starti, endi]. An arrangement of pairs is valid if for every index i where 1 <= i < pairs.length, we have endi-1 == starti.

Return any valid arrangement of pairs.

Note: The inputs will be generated such that there exists a valid arrangement of pairs.

 
Example 1:


Input: pairs = [[5,1],[4,5],[11,9],[9,4]]
Output: [[11,9],[9,4],[4,5],[5,1]]
Explanation:
This is a valid arrangement since endi-1 always equals starti.
end0 = 9 == 9 = start1 
end1 = 4 == 4 = start2
end2 = 5 == 5 = start3


Example 2:


Input: pairs = [[1,3],[3,2],[2,1]]
Output: [[1,3],[3,2],[2,1]]
Explanation:
This is a valid arrangement since endi-1 always equals starti.
end0 = 3 == 3 = start1
end1 = 2 == 2 = start2
The arrangements [[2,1],[1,3],[3,2]] and [[3,2],[2,1],[1,3]] are also valid.


Example 3:


Input: pairs = [[1,2],[1,3],[2,1]]
Output: [[1,2],[2,1],[1,3]]
Explanation:
This is a valid arrangement since endi-1 always equals starti.
end0 = 2 == 2 = start1
end1 = 1 == 1 = start2


 
Constraints:


	1 <= pairs.length <= 105
	pairs[i].length == 2
	0 <= starti, endi <= 109
	starti != endi
	No two pairs are exactly the same.
	There exists a valid arrangement of pairs.

---

### 💡 Solution (Language)

```cpp
// Paste your solution here


---

## AI Generated Solution

To solve the problem "Valid Arrangement of Pairs" from LeetCode, we need to create an arrangement of pairs based on their connections such that each pair can only be used once and must follow a specific order—essentially forming an Eulerian path in a directed graph.

### Problem Summary
Given an array of pairs where each pair consists of two integers, we need to determine if we can form a valid sequence of pairs such that the second element of one pair matches the first element of the next pair. The output should be a sequence of pairs that represent this valid arrangement.

To achieve this, we will use the following approach:

1. **Graph Representation**: We will represent each pair as a directed edge in a graph, where the first element of the pair is the start of the edge and the second element is the end.

2. **Degree Calculation**: We need to count the in-degrees and out-degrees of each vertex (number). An Eulerian path exists in a directed graph if at most one vertex has (out-degree - in-degree = 1), at most one vertex has (in-degree - out-degree = 1), and all other vertices have equal in-degree and out-degree.

3. **Depth-First Search (DFS)**: We can utilize a DFS to reconstruct the path starting from a vertex that has (out-degree - in-degree = 1) or from any vertex if all degrees are balanced.

4. **Path Reconstruction**: Since we need to construct the path in a specific order, we should use a priority queue or a similar structure to ensure we process the vertices in the correct order.

### C++ Solution

Here is how the C++ solution may look:

```cpp
#include <vector>
#include <unordered_map>
#include <stack>
#include <algorithm>

using namespace std;

class Solution {
public:
    vector<vector<int>> validArrangement(vector<vector<int>>& pairs) {
        unordered_map<int, unordered_multiset<int>> graph; // adjacency list representation
        unordered_map<int, int> outDegree, inDegree;
        
        // Build the graph and count degrees
        for (const auto& pair : pairs) {
            graph[pair[0]].insert(pair[1]);
            outDegree[pair[0]]++;
            inDegree[pair[1]]++;
        }

        // Start vertex for Eulerian path
        int start = pairs[0][0]; // default start point
        for (const auto& [node, outDeg] : outDegree) {
            if (outDeg > inDegree[node]) {
                start = node; // find a start node with excess out degree
                break;
            }
        }

        // Use stack for DFS
        stack<int> stk;
        vector<vector<int>> result;

        // DFS to find the Eulerian path
        stk.push(start);
        while (!stk.empty()) {
            int u = stk.top();
            while (!graph[u].empty()) {
                int v = *graph[u].begin(); // get the next vertex to visit
                graph[u].erase(graph[u].begin()); // remove the edge
                stk.push(v);
                u = v; // move to the next vertex
            }
            result.push_back({u, start}); // add to the result
            stk.pop();
        }

        // Reverse the result
        reverse(result.begin(), result.end());
        
        return result;
    }
};
```

### Explanation of the Code:

1. **Graph Construction**:
   We create an adjacency list using `unordered_map<int, unordered_multiset<int>>` to store all edges, alongside maintaining the out-degrees and in-degrees of the vertices.

2. **Finding the Start Node**:
   The starting point is determined by checking which node (if any) has more out-degrees than in-degrees. If all nodes have balanced degrees, we start from any one of them.

3. **DFS Implementation**:
   We perform a depth-first search using a stack. At each step, we explore all outgoing edges and push the next vertex to the stack until no outgoing edges are left.

4. **Result Construction**:
   While popping from the stack, we add the node to our result. We reverse the result at the end to ensure the correct order of the pairs as they must be outputted from the start to the end of the path.

This approach efficiently finds the valid arrangement of pairs to yield an Eulerian path, if it exists, taking into account the specified constraints.