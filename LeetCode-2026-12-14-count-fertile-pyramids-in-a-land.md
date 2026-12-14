# LeetCode Daily – 2026-12-14

## 🧠 Problem #2088 – **Count Fertile Pyramids in a Land**
**Difficulty:** Hard  
**Link:** [LeetCode Problem](https://leetcode.com/problems/count-fertile-pyramids-in-a-land)

---

### 📝 Problem Description

A farmer has a rectangular grid of land with m rows and n columns that can be divided into unit cells. Each cell is either fertile (represented by a 1) or barren (represented by a 0). All cells outside the grid are considered barren.

A pyramidal plot of land can be defined as a set of cells with the following criteria:


	The number of cells in the set has to be greater than 1 and all cells must be fertile.
	The apex of a pyramid is the topmost cell of the pyramid. The height of a pyramid is the number of rows it covers. Let (r, c) be the apex of the pyramid, and its height be h. Then, the plot comprises of cells (i, j) where r <= i <= r + h - 1 and c - (i - r) <= j <= c + (i - r).


An inverse pyramidal plot of land can be defined as a set of cells with similar criteria:


	The number of cells in the set has to be greater than 1 and all cells must be fertile.
	The apex of an inverse pyramid is the bottommost cell of the inverse pyramid. The height of an inverse pyramid is the number of rows it covers. Let (r, c) be the apex of the pyramid, and its height be h. Then, the plot comprises of cells (i, j) where r - h + 1 <= i <= r and c - (r - i) <= j <= c + (r - i).


Some examples of valid and invalid pyramidal (and inverse pyramidal) plots are shown below. Black cells indicate fertile cells.

Given a 0-indexed m x n binary matrix grid representing the farmland, return the total number of pyramidal and inverse pyramidal plots that can be found in grid.

 
Example 1:


Input: grid = [[0,1,1,0],[1,1,1,1]]
Output: 2
Explanation: The 2 possible pyramidal plots are shown in blue and red respectively.
There are no inverse pyramidal plots in this grid. 
Hence total number of pyramidal and inverse pyramidal plots is 2 + 0 = 2.


Example 2:


Input: grid = [[1,1,1],[1,1,1]]
Output: 2
Explanation: The pyramidal plot is shown in blue, and the inverse pyramidal plot is shown in red. 
Hence the total number of plots is 1 + 1 = 2.


Example 3:


Input: grid = [[1,1,1,1,0],[1,1,1,1,1],[1,1,1,1,1],[0,1,0,0,1]]
Output: 13
Explanation: There are 7 pyramidal plots, 3 of which are shown in the 2nd and 3rd figures.
There are 6 inverse pyramidal plots, 2 of which are shown in the last figure.
The total number of plots is 7 + 6 = 13.


 
Constraints:


	m == grid.length
	n == grid[i].length
	1 <= m, n <= 1000
	1 <= m * n <= 105
	grid[i][j] is either 0 or 1.

---

### 💡 Solution (Language)

```cpp
// Paste your solution here


---

## AI Generated Solution

To solve the problem of counting fertile pyramids in a land, we need to start by understanding the concept of a pyramid in this context. A pyramid made of cells in a 2D grid consists of a peak cell and a series of layers beneath it, forming a triangular shape. Each layer of the pyramid decreases in width as you go down, and all the cells in the pyramid must be fertile.

### Problem Breakdown
The task is to identify all possible pyramids that can be formed in the grid, where:
- A pyramid of height `h` has its peak at cell `(i, j)` and consists of cells such that:
  - The top layer is at `(i, j)`.
  - The second layer consists of cells `(i + 1, j - 1)` and `(i + 1, j + 1)`.
  - The third layer consists of cells `(i + 2, j - 2)`, `(i + 2, j - 1)`, `(i + 2, j)`, `(i + 2, j + 1)`, and `(i + 2, j + 2)`, and so on.
  
To efficiently count the number of pyramids, we can leverage dynamic programming.

### Dynamic Programming Approach
1. **Define a DP Table**: Create a 2D array `h[i][j]` where `h[i][j]` indicates the maximum height of the pyramid with its peak at cell `(i, j)`.

2. **Initialize the DP Table**: If the cell `(i, j)` is fertile (denoted by 1), then the maximum height it can have, at the very least, is 1 (the cell itself).

3. **Fill the DP Table**: For each cell that is fertile, calculate what the maximum height it can reach is by checking the cells directly below it. Specifically:
   - To find the height of the pyramid at `(i, j)`, check the heights of the pyramids at `(i+1, j-1)` and `(i+1, j)` (since these are the potential bottom cells of the pyramid).
   - The height at `(i, j)` can be defined as:
     \[
     h[i][j] = 1 + \min(h[i+1][j-1], h[i+1][j])
     \]
   - This captures the fact that the bottom layers need to be at least as tall as the top layer.

4. **Count the Pyramids**: For each `(i, j)` where we computed `h[i][j]`, if `h[i][j] = k`, then there are `k` pyramids with this cell as the peak.

### Implementation
Here is how this can be implemented in C++:

```cpp
#include <vector>
using namespace std;

class Solution {
public:
    int countPyramids(vector<vector<int>>& land) {
        int rows = land.size();
        int cols = land[0].size();
        // Dynamic programming table to store heights of pyramids
        vector<vector<int>> height(rows, vector<int>(cols, 0));
        int count = 0;

        // Traverse the land grid from bottom to top
        for (int i = rows - 1; i >= 0; i--) {
            for (int j = 0; j < cols; j++) {
                if (land[i][j] == 1) {
                    // If at the last row, maximum height of pyramid is 1
                    if (i == rows - 1) {
                        height[i][j] = 1;
                    } else {
                        // Check pyramid height from previous row
                        if (j > 0 && j < cols - 1) {
                            height[i][j] = 1 + min(height[i + 1][j - 1], height[i + 1][j]);
                        } else {
                            height[i][j] = 1;
                        }
                    }
                    // Count the number of pyramids with peak at (i,j)
                    count += height[i][j];
                }
            }
        }
        return count;
    }
};
```

### Explanation of the Code:
- We first declare the necessary variables and create a `height` matrix to keep track of the maximum pyramid height for each cell.
- We loop through each cell of `land` in a bottom-up manner, checking if the cell is fertile (`land[i][j] == 1`).
- In the nested loop, we update the height of pyramids using the DP relationship derived above.
- Finally, we accumulate the total count of pyramids based on the value of `height[i][j]`.

This solution is efficient and runs in O(N * M) time, where N is the number of rows and M is the number of columns in the grid.