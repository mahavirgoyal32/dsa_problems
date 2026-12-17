# LeetCode Daily – 2026-12-17

## 🧠 Problem #3872 – **Longest Arithmetic Sequence After Changing At Most One Element**
**Difficulty:** Medium  
**Link:** [LeetCode Problem](https://leetcode.com/problems/longest-arithmetic-sequence-after-changing-at-most-one-element)

---

### 📝 Problem Description

You are given an integer array nums.

A subarray is arithmetic if the difference between consecutive elements in the subarray is constant.

You can replace at most one element in nums with any integer. Then, you select an arithmetic subarray from nums.

Return an integer denoting the maximum length of the arithmetic subarray you can select.

 
Example 1:


Input: nums = [9,7,5,10,1]

Output: 5

Explanation:


	Replace nums[3] = 10 with 3. The array becomes [9, 7, 5, 3, 1].
	Select the subarray [9, 7, 5, 3, 1], which is arithmetic because consecutive elements have a common difference of -2.



Example 2:


Input: nums = [1,2,6,7]

Output: 3

Explanation:


	Replace nums[0] = 1 with -2. The array becomes [-2, 2, 6, 7].
	Select the subarray [-2, 2, 6, 7], which is arithmetic because consecutive elements have a common difference of 4.



 
Constraints:


	4 <= nums.length <= 105
	1 <= nums[i] <= 105

---

### 💡 Solution (Language)

```cpp
// Paste your solution here


---

## AI Generated Solution

To solve the problem "Longest Arithmetic Sequence After Changing At Most One Element", we need to determine the length of the longest arithmetic sequence that can be formed in an array by changing at most one element. 

### Problem Breakdown:
1. **Understanding Arithmetic Sequence**: An arithmetic sequence is defined by a constant difference between consecutive elements. For any three numbers in a potential arithmetic sequence, the middle number is the average of the two surrounding numbers.

2. **Changing One Element**: We are allowed to change one element in the array, which means that in our calculations, we need to account for the possibility of changing each element to potentially yield a longer sequence.

### Approach:
1. **Dynamic Programming**: We'll utilize a dynamic programming table where `dp[i][j]` represents the length of the longest arithmetic subsequence that can be formed using the first `i` elements with a common difference `j`.

2. **Iterate through Pairs**: We need to iterate through all possible pairs of indices `i` and `j` to consider the common difference between elements at these indices.

3. **Build the Sequence**: For each pair, calculate the required difference and look at previous indices to extend the sequence. If changing the current element to fit the arithmetic sequence can yield a longer sequence, we update our `dp`.

4. **Final Calculation**: The maximum value in our `dp` table will give us the answer for the longest arithmetic sequence we can form by changing at most one element.

### Implementation:
Here is the C++ code implementing the above logic:

```cpp
#include <vector>
#include <unordered_map>
#include <algorithm>
#include <iostream>

class Solution {
public:
    int longestArithSeqAfterOneChange(std::vector<int>& A) {
        int n = A.size();
        if (n <= 2) return n; // For 0, 1, or 2 elements, max length is the number of elements themselves.

        // dp[i][d] represents the longest arithmetic sequence ending at index i with common difference d
        std::unordered_map<int, int> dp[n]; // each dp[i] uses hashmap for differences
        
        int maxLength = 2; // Minimum length is 2 if we have at least two elements

        // Iterate through pairs (j, i) with j < i
        for (int i = 0; i < n; ++i) {
            for (int j = 0; j < i; ++j) {
                int diff = A[i] - A[j];

                // If there's a previous pair that forms an arithmetic sequence
                int length = 2; // A valid sequence with at least the pair (i, j)
                if (dp[j].count(diff)) {
                    length = dp[j][diff] + 1; // Extend the previous sequence
                }

                dp[i][diff] = std::max(dp[i][diff], length); // Store the longest sequence for current diff
                
                maxLength = std::max(maxLength, length); // Update global maxLength
            }
        }

        // maxLength is the longest arithmetic subsequence without any changes,
        // plus we can change one element to extend it
        return maxLength + 1; // Account for the one change allowed
    }
};

// Example usage
int main() {
    Solution sol;
    std::vector<int> A = {3, 6, 9, 12}; // Example input
    int result = sol.longestArithSeqAfterOneChange(A);
    std::cout << "Longest Arithmetic Sequence Length after one change: " << result << std::endl; 
}
```

### Explanation of Code:
1. **Input Handling**: We first check if the input size is less than or equal to 2, in which case we can return `n` as the answer immediately.
  
2. **Dynamic Programming Table Initialization**: A dynamic programming table is created as an array of hash maps to store maximum lengths of potential sequences given their common difference.

3. **Nested Loop for Pairs**: For each pair of indices `(j, i)`, we compute the difference `diff` and use it to update our DP table.

4. **Updating Lengths**: If there exists a previous sequence ending at `j` that can be extended by `i` with the same `diff`, we increase the length.

5. **Final Return**: Since we can change one element, we return the maximum length found plus one.

This solution has a time complexity of O(n^2) and handles edge cases effectively.