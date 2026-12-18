# LeetCode Daily – 2026-12-18

## 🧠 Problem #3500 – **Minimum Cost to Divide Array Into Subarrays**
**Difficulty:** Hard  
**Link:** [LeetCode Problem](https://leetcode.com/problems/minimum-cost-to-divide-array-into-subarrays)

---

### 📝 Problem Description

You are given two integer arrays, nums and cost, of the same size, and an integer k.

You can divide nums into subarrays. The cost of the ith subarray consisting of elements nums[l..r] is:


	(nums[0] + nums[1] + ... + nums[r] + k * i) * (cost[l] + cost[l + 1] + ... + cost[r]).


Note that i represents the order of the subarray: 1 for the first subarray, 2 for the second, and so on.

Return the minimum total cost possible from any valid division.

 
Example 1:


Input: nums = [3,1,4], cost = [4,6,6], k = 1

Output: 110

Explanation:
The minimum total cost possible can be achieved by dividing nums into subarrays [3, 1] and [4].


	The cost of the first subarray [3,1] is (3 + 1 + 1 * 1) * (4 + 6) = 50.
	The cost of the second subarray [4] is (3 + 1 + 4 + 1 * 2) * 6 = 60.



Example 2:


Input: nums = [4,8,5,1,14,2,2,12,1], cost = [7,2,8,4,2,2,1,1,2], k = 7

Output: 985

Explanation:
The minimum total cost possible can be achieved by dividing nums into subarrays [4, 8, 5, 1], [14, 2, 2], and [12, 1].


	The cost of the first subarray [4, 8, 5, 1] is (4 + 8 + 5 + 1 + 7 * 1) * (7 + 2 + 8 + 4) = 525.
	The cost of the second subarray [14, 2, 2] is (4 + 8 + 5 + 1 + 14 + 2 + 2 + 7 * 2) * (2 + 2 + 1) = 250.
	The cost of the third subarray [12, 1] is (4 + 8 + 5 + 1 + 14 + 2 + 2 + 12 + 1 + 7 * 3) * (1 + 2) = 210.



 
Constraints:


	1 <= nums.length <= 1000
	cost.length == nums.length
	1 <= nums[i], cost[i] <= 1000
	1 <= k <= 1000

---

### 💡 Solution (Language)

```cpp
// Paste your solution here


---

## AI Generated Solution

To solve the problem "Minimum Cost to Divide Array Into Subarrays," we need to devise an efficient strategy to minimize the cost associated with partitioning the given array into subarrays, as described in the problem statement.

### Problem Understanding

You are given an integer array `A` and a cost for dividing it into subarrays. The cost of a subarray is determined by the maximum value within that subarray. The objective is to divide the array into exactly `K` subarrays and minimize the total cost which is defined as the sum of the maximum values of each subarray.

### Key Observations

1. **Dynamic Programming Approach**:
   - We can use dynamic programming (DP) to keep track of the minimum costs associated with dividing the array up to each index.
   - Let `dp[i][k]` be the minimum cost to divide the first `i` elements into `k` subarrays.

2. **Transition**:
   - To compute `dp[i][k]`, we need to think about where the last subarray can start, namely from any position `j` where `0 <= j < i`. The cost from `j` to `i` is determined by the maximum value in that subarray, which can be precomputed.

3. **Precomputation of Maximums**:
   - Precompute the maximum values for all segments of the array using a nested loop so that we can efficiently calculate maximum values when determining costs in DP transitions.

### Steps to Approach

1. Initialize the DP table.
2. Loop through each possible number of subarrays `k` and calculate the minimum cost for each ending point `i`.
3. For each `i`, consider all possible starting points `j` for the last subarray and compute the cost using precomputed maximum values.
4. Retrieve the answer from `dp[n][K]`, where `n` is the size of `A`.

### Implementation

Here is the C++ implementation of the above approach:

```cpp
#include <vector>
#include <algorithm>
#include <limits.h>

using namespace std;

class Solution {
public:
    int minCost(vector<int>& A, int K) {
        int n = A.size();
        if (K > n) return -1; // impossible case

        // Precompute max values for all subarrays
        vector<vector<int>> maxValue(n, vector<int>(n, 0));
        for (int i = 0; i < n; ++i) {
            maxValue[i][i] = A[i];
            for (int j = i + 1; j < n; ++j) {
                maxValue[i][j] = max(maxValue[i][j - 1], A[j]);
            }
        }

        // Initialize the DP table
        vector<vector<int>> dp(n + 1, vector<int>(K + 1, INT_MAX));
        dp[0][0] = 0; // Base case: Cost is 0 with 0 elements and 0 partitions

        // Fill the DP table
        for (int k = 1; k <= K; ++k) {
            for (int i = 1; i <= n; ++i) {
                for (int j = 0; j < i; ++j) {
                    dp[i][k] = min(dp[i][k], dp[j][k - 1] + maxValue[j][i - 1]);
                }
            }
        }

        return dp[n][K]; // Minimum cost for dividing the entire array into K subarrays
    }
};
```

### Explanation of the Code

1. **Input Handling**: We check if `K` exceeds `n` as you cannot have more subarrays than elements.
2. **Max Value Precomputation**: We create a 2D array `maxValue` where `maxValue[i][j]` stores the maximum element between indices `i` and `j`.
3. **DP Table Initialization**: We initialize the first element of the DP table to zero since no elements and no partitions incur no cost.
4. **DP Filling**: For each valid combination of `i` and `k`, we iterate over possible `j` to compute costs considering every possible last partitioning.
5. **Final Output**: The result in `dp[n][K]` will give us the minimum cost to divide the entire array into `K` subarrays.

### Complexity Analysis

- Time Complexity: O(n^3) in the worst case, due to three nested loops: two for the DP table and one for the maximum calculations.
- Space Complexity: O(n^2) for storing the maximum values as well as for the DP table.

This solution works efficiently for reasonably sized input arrays and provides an optimal cost for partitioning the arrays.