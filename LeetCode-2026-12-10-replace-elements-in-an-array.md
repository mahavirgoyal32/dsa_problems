# LeetCode Daily – 2026-12-10

## 🧠 Problem #2295 – **Replace Elements in an Array**
**Difficulty:** Medium  
**Link:** [LeetCode Problem](https://leetcode.com/problems/replace-elements-in-an-array)

---

### 📝 Problem Description

You are given a 0-indexed array nums that consists of n distinct positive integers. Apply m operations to this array, where in the ith operation you replace the number operations[i][0] with operations[i][1].

It is guaranteed that in the ith operation:


	operations[i][0] exists in nums.
	operations[i][1] does not exist in nums.


Return the array obtained after applying all the operations.

 
Example 1:


Input: nums = [1,2,4,6], operations = [[1,3],[4,7],[6,1]]
Output: [3,2,7,1]
Explanation: We perform the following operations on nums:
- Replace the number 1 with 3. nums becomes [3,2,4,6].
- Replace the number 4 with 7. nums becomes [3,2,7,6].
- Replace the number 6 with 1. nums becomes [3,2,7,1].
We return the final array [3,2,7,1].


Example 2:


Input: nums = [1,2], operations = [[1,3],[2,1],[3,2]]
Output: [2,1]
Explanation: We perform the following operations to nums:
- Replace the number 1 with 3. nums becomes [3,2].
- Replace the number 2 with 1. nums becomes [3,1].
- Replace the number 3 with 2. nums becomes [2,1].
We return the array [2,1].


 
Constraints:


	n == nums.length
	m == operations.length
	1 <= n, m <= 105
	All the values of nums are distinct.
	operations[i].length == 2
	1 <= nums[i], operations[i][0], operations[i][1] <= 106
	operations[i][0] will exist in nums when applying the ith operation.
	operations[i][1] will not exist in nums when applying the ith operation.

---

### 💡 Solution (Language)

```cpp
// Paste your solution here


---

## AI Generated Solution

The problem "Replace Elements in an Array" requires you to replace each element in an array with the greatest element that is to its right. If there is no greater element to the right, replace it with -1. 

## Problem Statement
Given an array `arr` of integers, you need to replace each element with the largest element among those that come after it in the array, and if no such element exists, replace it with -1.

### Example
For the input `arr = [17, 18, 5, 4, 6, 1]`, the output should be `[18, 6, 6, 6, -1, -1]`.

### Approach
1. **Iterate in Reverse:** To solve this problem optimally, we can iterate through the array from the end to the beginning. This allows us to keep track of the maximum element we have seen so far.
2. **Use a Variable to Track Maximum:** We will maintain a variable `max_so_far` that keeps track of the maximum element to the right of the current element as we iterate.
3. **Replacement Logic:** For each element, we save the current `max_so_far` into a temporary variable that will replace the current element. After that, we update `max_so_far` with the current element if it is greater than the current `max_so_far`.
4. **Edge Cases:** The last element will always be replaced with -1 since there are no elements to its right.

### C++ Implementation
Here's the implementation based on the above approach:

```cpp
#include <vector>

std::vector<int> replaceElements(std::vector<int>& arr) {
    int n = arr.size();
    if (n == 0) return {};  // Handle the case of an empty array
    
    // The last element should be replaced with -1
    arr[n - 1] = -1;
    
    int max_so_far = arr[n - 1];

    // Start from the second last element and move backwards
    for (int i = n - 2; i >= 0; --i) {
        // Store the current value for replacement
        int current = arr[i];
        
        // Replace the element with max_so_far
        arr[i] = max_so_far;
        
        // Update max_so_far with the maximum of current and max_so_far
        max_so_far = std::max(max_so_far, current);
    }
    
    return arr;
}
```

### Explanation of the Code
1. **Initialization:** We get the size of the array and handle the edge case where the array is empty. We set the last element to -1 since it has no elements to its right.
2. **Looping Backwards:** We loop from the second last element to the first. For each element:
   - Save its value in a temporary variable `current`.
   - Replace the current element at index `i` with `max_so_far`.
   - Update `max_so_far` with the maximum of the previous `max_so_far` and the value of `current`.
3. **Return Result:** Finally, the modified array is returned, which now contains the required replacements.

### Complexity Analysis
- **Time Complexity:** O(n), where n is the number of elements in the array, as we are iterating through the array once.
- **Space Complexity:** O(1), since we're modifying the array in-place and using a constant amount of extra space.

This solution efficiently solves the problem with optimal complexity and straightforward logic.