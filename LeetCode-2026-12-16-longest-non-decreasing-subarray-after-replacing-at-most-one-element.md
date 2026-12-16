# LeetCode Daily – 2026-12-16

## 🧠 Problem #3738 – **Longest Non-Decreasing Subarray After Replacing at Most One Element**
**Difficulty:** Medium  
**Link:** [LeetCode Problem](https://leetcode.com/problems/longest-non-decreasing-subarray-after-replacing-at-most-one-element)

---

### 📝 Problem Description

You are given an integer array nums.

You are allowed to replace at most one element in the array with any other integer value of your choice.

Return the length of the longest non-decreasing subarray that can be obtained after performing at most one replacement.

An array is said to be non-decreasing if each element is greater than or equal to its previous one (if it exists).

 
Example 1:


Input: nums = [1,2,3,1,2]

Output: 4

Explanation:

Replacing nums[3] = 1 with 3 gives the array [1, 2, 3, 3, 2].

The longest non-decreasing subarray is [1, 2, 3, 3], which has a length of 4.


Example 2:


Input: nums = [2,2,2,2,2]

Output: 5

Explanation:

All elements in nums are equal, so it is already non-decreasing and the entire nums forms a subarray of length 5.


 
Constraints:


	1 <= nums.length <= 105
	-109 <= nums[i] <= 109​​​​​​​

---

### 💡 Solution (Language)

```cpp
// Paste your solution here


---

## AI Generated Solution

To solve the problem of finding the longest non-decreasing subarray after replacing at most one element, we can use a two-pointer (or sliding window) approach. The goal is to maintain a window where all elements are either in non-decreasing order or can be made so by replacing at most one element.

Here's the structured plan to solve the problem:

1. **Initialize Variables**: We'll need two pointers (`left` and `right`) to represent the current window and a variable to track the maximum length of the window found.

2. **Iterate with Right Pointer**: Loop through the array with the right pointer. For each element:
   - Check if it's valid to include it in the current window. Specifically, check if it's greater than the element before it (right - 1) or if it can be made so by replacing one element.
  
3. **Adjust Left Pointer if Invalid**: If adding the current element at the right pointer breaks the non-decreasing order and we can't replace any current elements:
   - Increment the left pointer to shrink the window from the left until the condition becomes valid again.

4. **Update Maximum Length**: After each adjustment, update the maximum length of the non-decreasing subarray found so far.

Here's how you can implement this logic in C++:

```cpp
#include <vector>
#include <algorithm>

using namespace std;

class Solution {
public:
    int longestNonDecreasingSubarray(vector<int>& nums) {
        int n = nums.size();
        if (n == 0) return 0;

        int left = 0;
        int maxLength = 1; // At least one element can be non-decreasing
        int lastReplace = -1; // To track the last index we replaced

        for (int right = 1; right < n; ++right) {
            if (nums[right] < nums[right - 1]) {
                // If we need to replace an element
                if (lastReplace == -1) {
                    lastReplace = right - 1; // Mark the last element to be replaced
                } else {
                    // We've already replaced one element, need to move left pointer
                    left = lastReplace + 1; // Move left one past the last replaced
                    lastReplace = right - 1; // Current one is also a candidate
                }
            }
            // Update maxLength, ensuring to count the window correctly
            maxLength = max(maxLength, right - left + 1);
        }

        return maxLength;
    }
};
```

### Explanation of the Implementation:

- We start with the initialization of `maxLength` to 1 since a single element is trivially non-decreasing.
  
- We iterate through the array with the `right` pointer starting from the second element (index 1).

- If the current element `nums[right]` is less than the previous element `nums[right - 1]`, it indicates a potential problem in maintaining a non-decreasing order. If we haven't made a replacement yet (`lastReplace == -1`), we mark the index `right - 1` for replacement. If we have already marked an index to replace (`lastReplace != -1`), we need to move the `left` pointer right past the last replaced index to find a new potential non-decreasing window.

- We continuously update the `maxLength` based on the current window defined by `left` and `right`.

This algorithm runs in O(n) time complexity, as each index is processed at most twice (once by the right pointer and once by the left pointer), making it efficient for large input sizes.