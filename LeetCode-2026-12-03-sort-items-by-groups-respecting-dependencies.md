# LeetCode Daily – 2026-12-03

## 🧠 Problem #1203 – **Sort Items by Groups Respecting Dependencies**
**Difficulty:** Hard  
**Link:** [LeetCode Problem](https://leetcode.com/problems/sort-items-by-groups-respecting-dependencies)

---

### 📝 Problem Description

There are n items each belonging to zero or one of m groups where group[i] is the group that the i-th item belongs to and it&#39;s equal to -1 if the i-th item belongs to no group. The items and the groups are zero indexed. A group can have no item belonging to it.

Return a sorted list of the items such that:


	The items that belong to the same group are next to each other in the sorted list.
	There are some relations between these items where beforeItems[i] is a list containing all the items that should come before the i-th item in the sorted array (to the left of the i-th item).


Return any solution if there is more than one solution and return an empty list if there is no solution.

 
Example 1:




Input: n = 8, m = 2, group = [-1,-1,1,0,0,1,0,-1], beforeItems = [[],[6],[5],[6],[3,6],[],[],[]]
Output: [6,3,4,1,5,2,0,7]


Example 2:


Input: n = 8, m = 2, group = [-1,-1,1,0,0,1,0,-1], beforeItems = [[],[6],[5],[6],[3],[],[4],[]]
Output: []
Explanation: This is the same as example 1 except that 4 needs to be before 6 in the sorted list.


 
Constraints:


	1 <= m <= n <= 3 * 104
	group.length == beforeItems.length == n
	-1 <= group[i] <= m - 1
	0 <= beforeItems[i].length <= n - 1
	0 <= beforeItems[i][j] <= n - 1
	i != beforeItems[i][j]
	beforeItems[i] does not contain duplicates elements.

---

### 💡 Solution (Language)

```cpp
// Paste your solution here


---

## AI Generated Solution

Certainly! The problem "Sort Items by Groups Respecting Dependencies" involves sorting items that belong to various groups, where certain items depend on others. The core challenge is to ensure that items are not only sorted within their groups but also respect the dependencies between items across different groups.

### Problem Breakdown

1. **Graph Representation**:
    - Each item can be visualized as a node in a graph.
    - Dependencies can be visualized as directed edges between nodes (items).

2. **Topological Sorting**:
    - Since the problem involves dependencies, we will use topological sorting to sort both the items and the groups.
    - For each group, we need to ensure that items within groups are sorted respecting their internal dependencies.
    - We should also sort the groups based on the dependencies between them.

### Steps to Solve the Problem

1. **Build the Graph**:
    - Construct the dependency graph for the items and also for the groups.
  
2. **Topological Sort for Items**:
    - Perform a topological sort on the items using Kahn's algorithm or DFS to find a valid sequence.

3. **Topological Sort for Groups**:
    - After sorting items, build a dependency graph for groups from the dependencies of the items, and perform another topological sort on the groups.

4. **Output**:
    - If either sorting fails (i.e., there's a cycle), then return an empty list. If successful, return the sorted list of items respecting both their internal group ordering and inter-group dependencies.

### C++ Implementation

Below is the C++ implementation based on the above logic.

```cpp
#include <iostream>
#include <vector>
#include <unordered_map>
#include <unordered_set>
#include <queue>

using namespace std;

class Solution {
public:
    vector<int> sortItems(int n, int m, vector<int>& group, vector<vector<int>>& beforeItems) {
        // Step 1: Assign unused groups
        for (int i = 0; i < n; ++i) {
            if (group[i] == -1) {
                group[i] = m;
                m++; // New group
            }
        }
        
        // Step 2: Create item graph and group graph
        vector<vector<int>> itemGraph(n), groupGraph(m);
        vector<int> itemIndegree(n, 0), groupIndegree(m, 0);

        for (int i = 0; i < n; ++i) {
            for (int before : beforeItems[i]) {
                itemGraph[before].push_back(i);
                itemIndegree[i]++;
                
                int groupBefore = group[before];
                int groupCurrent = group[i];
                if (groupBefore != groupCurrent) {
                    groupGraph[groupBefore].push_back(groupCurrent);
                    groupIndegree[groupCurrent]++;
                }
            }
        }

        // Step 3: Topological sort for items
        vector<int> sortedItems = topologicalSort(itemGraph, itemIndegree);
        if (sortedItems.empty()) return {}; // Cycle detected

        // Step 4: Topological sort for groups
        vector<int> sortedGroups = topologicalSort(groupGraph, groupIndegree);
        if (sortedGroups.empty()) return {}; // Cycle detected

        // Step 5: Map from group to sorted items
        unordered_map<int, vector<int>> groupToItems;
        for (int item : sortedItems) {
            groupToItems[group[item]].push_back(item);
        }

        // Step 6: Assemble final result
        vector<int> result;
        for (int groupId : sortedGroups) {
            if (groupToItems.count(groupId)) {
                result.insert(result.end(), groupToItems[groupId].begin(), groupToItems[groupId].end());
            }
        }
        return result;
    }

private:
    vector<int> topologicalSort(const vector<vector<int>>& graph, vector<int>& indegree) {
        int n = graph.size();
        vector<int> sorted;
        queue<int> q;

        // Initialize the queue with nodes of indegree zero
        for (int i = 0; i < n; ++i) {
            if (indegree[i] == 0) {
                q.push(i);
            }
        }

        while (!q.empty()) {
            int node = q.front();
            q.pop();
            sorted.push_back(node);

            for (int neighbor : graph[node]) {
                indegree[neighbor]--;
                if (indegree[neighbor] == 0) {
                    q.push(neighbor);
                }
            }
        }

        return sorted.size() == n ? sorted : vector<int>(); // Return empty if there's a cycle
    }
};

int main() {
    Solution solution;
    vector<int> group = {-1, 0, 0, 1, 0};
    vector<vector<int>> beforeItems = {{}, {0}, {1}, {2}, {}};
    vector<int> result = solution.sortItems(5, 2, group, beforeItems);

    for (int item : result) {
        cout << item << " ";
    }
    cout << endl;

    return 0;
}
```

### Explanation of the Code

1. **Group Assignment**: Items that do not belong to any group (-1) are assigned a new group identifier.
  
2. **Graph Creation**: We create both item and group graphs, populating them with edges based on the dependencies specified. This is done using adjacency lists.

3. **Topological Sort Function**: A helper function is implemented to perform topological sorting using a queue. Nodes with zero indegree are processed, and their neighbors' indegrees are decremented accordingly. A check is implemented to detect cycles in the graph.

4. **Final Result Construction**: After successfully sorting both items and groups, we map sorted items to their respective groups and assemble the final output.

This solution effectively tackles dependencies and organizes items and groups in a valid order while ensuring efficiency via graph-based algorithms.