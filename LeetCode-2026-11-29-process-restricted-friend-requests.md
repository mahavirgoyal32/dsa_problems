# LeetCode Daily – 2026-11-29

## 🧠 Problem #2076 – **Process Restricted Friend Requests**
**Difficulty:** Hard  
**Link:** [LeetCode Problem](https://leetcode.com/problems/process-restricted-friend-requests)

---

### 📝 Problem Description

You are given an integer n indicating the number of people in a network. Each person is labeled from 0 to n - 1.

You are also given a 0-indexed 2D integer array restrictions, where restrictions[i] = [xi, yi] means that person xi and person yi cannot become friends, either directly or indirectly through other people.

Initially, no one is friends with each other. You are given a list of friend requests as a 0-indexed 2D integer array requests, where requests[j] = [uj, vj] is a friend request between person uj and person vj.

A friend request is successful if uj and vj can be friends. Each friend request is processed in the given order (i.e., requests[j] occurs before requests[j + 1]), and upon a successful request, uj and vj become direct friends for all future friend requests.

Return a boolean array result, where each result[j] is true if the jth friend request is successful or false if it is not.

Note: If uj and vj are already direct friends, the request is still successful.

 
Example 1:


Input: n = 3, restrictions = [[0,1]], requests = [[0,2],[2,1]]
Output: [true,false]
Explanation:
Request 0: Person 0 and person 2 can be friends, so they become direct friends. 
Request 1: Person 2 and person 1 cannot be friends since person 0 and person 1 would be indirect friends (1--2--0).


Example 2:


Input: n = 3, restrictions = [[0,1]], requests = [[1,2],[0,2]]
Output: [true,false]
Explanation:
Request 0: Person 1 and person 2 can be friends, so they become direct friends.
Request 1: Person 0 and person 2 cannot be friends since person 0 and person 1 would be indirect friends (0--2--1).


Example 3:


Input: n = 5, restrictions = [[0,1],[1,2],[2,3]], requests = [[0,4],[1,2],[3,1],[3,4]]
Output: [true,false,true,false]
Explanation:
Request 0: Person 0 and person 4 can be friends, so they become direct friends.
Request 1: Person 1 and person 2 cannot be friends since they are directly restricted.
Request 2: Person 3 and person 1 can be friends, so they become direct friends.
Request 3: Person 3 and person 4 cannot be friends since person 0 and person 1 would be indirect friends (0--4--3--1).


 
Constraints:


	2 <= n <= 1000
	0 <= restrictions.length <= 1000
	restrictions[i].length == 2
	0 <= xi, yi <= n - 1
	xi != yi
	1 <= requests.length <= 1000
	requests[j].length == 2
	0 <= uj, vj <= n - 1
	uj != vj

---

### 💡 Solution (Language)

```cpp
// Paste your solution here


---

## AI Generated Solution

The problem “Process Restricted Friend Requests” requires us to determine how many friend requests can be accepted while adhering to certain restrictions. Specifically, we are given two arrays: `friends` and `restrictions`. Each request in `friends` represents a potential friendship, while `restrictions` indicates pairs of users that cannot be friends if their respective users have a score that exceeds a certain threshold.

### Problem Breakdown

1. **Inputs**:
   - `friends`: A 2D array where each element is a pair of integers representing potential friends.
   - `restrictions`: A 2D array where each element is a pair indicating which users cannot be friends.

2. **Goal**: 
   - Count the number of friend requests that can be accepted without violating restrictions.

3. **Constraints**:
   - Users can only become friends if none of their restrictions prevent them from doing so.

### Solution Strategy

To solve this problem, we can use the Union-Find data structure (also known as Disjoint Set Union, DSU). This allows us to efficiently manage and check connections (friendships) among users, while also applying restrictions.

### Steps:

1. **Union-Find Structure**: 
   - Implement the Union-Find data structure to keep track of connected components of friends.
  
2. **Check Restrictions**:
   - For each potential friend request in the `friends` list, we need to check if adding this friendship violates any of the restrictions.

3. **Process Requests**:
   - For each request, if no restrictions apply (those pairs are not in the `restrictions` list), we can unite the users.
  
4. **Count Valid Friend Requests**:
   - Keep a count of how many requests are successfully processed.

Here’s the implementation with explanation in C++:

```cpp
#include <vector>
#include <unordered_map>
#include <utility>  // For std::pair
#include <algorithm>  // For std::find

class UnionFind {
public:
    UnionFind(int n) : parent(n), rank(n, 0) {
        for (int i = 0; i < n; ++i) {
            parent[i] = i;
        }
    }
    
    int find(int u) {
        if (parent[u] != u) {
            parent[u] = find(parent[u]); // Path compression
        }
        return parent[u];
    }

    void unite(int u, int v) {
        int pu = find(u);
        int pv = find(v);
        if (pu != pv) {
            if (rank[pu] < rank[pv]) {
                parent[pu] = pv;
            } else if (rank[pu] > rank[pv]) {
                parent[pv] = pu;
            } else {
                parent[pu] = pv;
                rank[pv]++;
            }
        }
    }

private:
    std::vector<int> parent;
    std::vector<int> rank;
};

int countValidFriendRequests(std::vector<std::vector<int>>& friends, 
                             std::vector<std::vector<int>>& restrictions) {
    int n = 0; // To represent the highest-numbered user
    for (const auto& pair : friends) {
        n = std::max(n, std::max(pair[0], pair[1]));
    }
    
    // Initialize Union-Find structure
    UnionFind uf(n + 1);
    
    // Check restrictions
    std::unordered_map<int, std::unordered_set<int>> restrictionMap;
    for (const auto& pair : restrictions) {
        restrictionMap[pair[0]].insert(pair[1]);
        restrictionMap[pair[1]].insert(pair[0]);
    }

    int count = 0;

    // Process each friend request
    for (const auto& pair : friends) {
        int u = pair[0];
        int v = pair[1];

        bool canBeFriends = true;

        // Check restrictions
        if (restrictionMap.find(u) != restrictionMap.end()) {
            if (restrictionMap[u].find(v) != restrictionMap[u].end()) {
                canBeFriends = false;
            }
        }
        if (restrictionMap.find(v) != restrictionMap.end()) {
            if (restrictionMap[v].find(u) != restrictionMap[v].end()) {
                canBeFriends = false;
            }
        }

        if (canBeFriends) {
            uf.unite(u, v);
            count++;
        }
    }

    return count;
}
```

### Explanation of the Code:

1. **Union-Find Class**: This class maintains the `parent` and `rank` of each user to support the union and find operations.
   - `find` uses path compression to speed up future queries.
   - `unite` connects two components based on their rank.

2. **Processing Inputs**: We compute the maximum user ID to know the size of the Union-Find structure.

3. **Building the Restriction Map**: We use a hash map to quickly check if a user is involved in restrictions.

4. **Processing Friend Requests**: For each request, we check if it violates any restrictions. If not, we unite the users and increment the valid request count.

5. **Return Valid Count**: Finally, we return how many friend requests can be accepted.

This approach ensures efficient handling of union and find operations and efficiently checks for restrictions.