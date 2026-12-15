# LeetCode Daily – 2026-12-15

## 🧠 Problem #1992 – **Find All Groups of Farmland**
**Difficulty:** Medium  
**Link:** [LeetCode Problem](https://leetcode.com/problems/find-all-groups-of-farmland)

---

### 📝 Problem Description

You are given a 0-indexed m x n binary matrix land where a 0 represents a hectare of forested land and a 1 represents a hectare of farmland.

To keep the land organized, there are designated rectangular areas of hectares that consist entirely of farmland. These rectangular areas are called groups. No two groups are adjacent, meaning farmland in one group is not four-directionally adjacent to another farmland in a different group.

land can be represented by a coordinate system where the top left corner of land is (0, 0) and the bottom right corner of land is (m-1, n-1). Find the coordinates of the top left and bottom right corner of each group of farmland. A group of farmland with a top left corner at (r1, c1) and a bottom right corner at (r2, c2) is represented by the 4-length array [r1, c1, r2, c2].

Return a 2D array containing the 4-length arrays described above for each group of farmland in land. If there are no groups of farmland, return an empty array. You may return the answer in any order.

 
Example 1:


Input: land = [[1,0,0],[0,1,1],[0,1,1]]
Output: [[0,0,0,0],[1,1,2,2]]
Explanation:
The first group has a top left corner at land[0][0] and a bottom right corner at land[0][0].
The second group has a top left corner at land[1][1] and a bottom right corner at land[2][2].


Example 2:


Input: land = [[1,1],[1,1]]
Output: [[0,0,1,1]]
Explanation:
The first group has a top left corner at land[0][0] and a bottom right corner at land[1][1].


Example 3:


Input: land = [[0]]
Output: []
Explanation:
There are no groups of farmland.


 
Constraints:


	m == land.length
	n == land[i].length
	1 <= m, n <= 300
	land consists of only 0&#39;s and 1&#39;s.
	Groups of farmland are rectangular in shape.

---

### 💡 Solution (Language)

```cpp
// Paste your solution here


---

## AI Generated Solution

Sure! Let's walk through the problem "Find All Groups of Farmland" on LeetCode with a solution in C++.

### Problem Explanation

You are given a 2D grid representing farmland, where `1` represents a part of farmland and `0` represents a part of the land that is not farmland. Our goal is to find all the distinct groups of farmland. A group of farmland is defined as a connected component of `1`s in the grid. The connection can be made in either vertical or horizontal direction (not diagonal).

For each group of farmland, we need to return the top-left and bottom-right coordinates which form a rectangle covering the entire group.

### Steps to Approach

1. **Iterate through the grid**: Traverse the entire grid and look for `1`s. Whenever we find a `1`, we will have encountered a new group of farmland.
  
2. **Record Coordinates**: For each group of farmland, we need to record the top-left and bottom-right corners. To achieve this, we can use a breadth-first search (BFS) or depth-first search (DFS) to explore the full extent of the group starting from the `1` we found.

3. **Mark Visited**: To ensure we don't process the same `1` again, we can change the value of `1` to `0` or maintain a separate visited structure.

4. **Add results**: Once the boundaries are found, we can store the result.

5. **Return Result**: Finally, return the list of all groups of farmland.

### C++ Code Implementation

Here is a C++ implementation of the above steps:

```cpp
#include <vector>
using namespace std;

class Solution {
public:
    vector<vector<int>> findFarmland(vector<vector<int>>& land) {
        int rows = land.size();
        int cols = land[0].size();
        vector<vector<int>> result;
        
        for (int i = 0; i < rows; ++i) {
            for (int j = 0; j < cols; ++j) {
                if (land[i][j] == 1) { // Found a piece of farmland
                    int x1 = i, y1 = j;
                    int x2 = i, y2 = j;

                    // Explore the rectangular group
                    while (x2 + 1 < rows && land[x2 + 1][j] == 1) {
                        x2++; // Expanding downwards
                    }
                    while (y2 + 1 < cols && land[i][y2 + 1] == 1) {
                        y2++; // Expanding rightwards
                    }
                    
                    // Mark the visited area as 0
                    for (int x = x1; x <= x2; ++x) {
                        for (int y = y1; y <= y2; ++y) {
                            land[x][y] = 0; // Mark as visited
                        }
                    }
                    
                    // Store the coordinates of the rectangle
                    result.push_back({x1, y1, x2, y2});
                }
            }
        }
        
        return result;
    }
};
```

### Explanation of the Code

1. **Loop through the Grid**: Two nested loops iterate through each cell in the grid.

2. **Finding Groups**: When a `1` is found (indicating farmland), we initialize the top-left corner coordinates `(x1, y1)` and set `(x2, y2)` also to start from those coordinates.

3. **Expanding the Rectangle**: The code checks in a downward and rightward manner, increasing `x2` and `y2` to cover all connected `1`s.

4. **Mark as Visited**: Once we have defined the boundaries of the farmland, we mark all cells within that rectangle as `0` so they won't be processed again.

5. **Store Result**: The coordinates of the rectangle are stored in `result`.

6. **Return Output**: After iterating through the entire grid, the resulting rectangles are returned.

This algorithm effectively finds all the groups of farmland in the grid by marking computed areas and is efficient with a complexity roughly O(m * n), where `m` is the number of rows and `n` is the number of columns in the grid.