# LeetCode Daily – 2026-12-20

## 🧠 Problem #2104 – **Sum of Subarray Ranges**
**Difficulty:** Medium  
**Link:** [LeetCode Problem](https://leetcode.com/problems/sum-of-subarray-ranges)

---

### 📝 Problem Description

You are given an integer array nums. The range of a subarray of nums is the difference between the largest and smallest element in the subarray.

Return the sum of all subarray ranges of nums.

A subarray is a contiguous non-empty sequence of elements within an array.

 
Example 1:


Input: nums = [1,2,3]
Output: 4
Explanation: The 6 subarrays of nums are the following:
[1], range = largest - smallest = 1 - 1 = 0 
[2], range = 2 - 2 = 0
[3], range = 3 - 3 = 0
[1,2], range = 2 - 1 = 1
[2,3], range = 3 - 2 = 1
[1,2,3], range = 3 - 1 = 2
So the sum of all ranges is 0 + 0 + 0 + 1 + 1 + 2 = 4.

Example 2:


Input: nums = [1,3,3]
Output: 4
Explanation: The 6 subarrays of nums are the following:
[1], range = largest - smallest = 1 - 1 = 0
[3], range = 3 - 3 = 0
[3], range = 3 - 3 = 0
[1,3], range = 3 - 1 = 2
[3,3], range = 3 - 3 = 0
[1,3,3], range = 3 - 1 = 2
So the sum of all ranges is 0 + 0 + 0 + 2 + 0 + 2 = 4.


Example 3:


Input: nums = [4,-2,-3,4,1]
Output: 59
Explanation: The sum of all subarray ranges of nums is 59.


 
Constraints:


	1 <= nums.length <= 1000
	-109 <= nums[i] <= 109


 
Follow-up: Could you find a solution with O(n) time complexity?

---

### 💡 Solution (Language)

```cpp
// Paste your solution here


---

## AI Generated Solution

The problem "Sum of Subarray Ranges" asks us to find the sum of the ranges of all possible subarrays of a given array. The range of a subarray is defined as the difference between the maximum and minimum elements of that subarray.

### Problem Breakdown
For any subarray from index `i` to index `j`:
- The maximum value in that subarray contributes positively to the range.
- The minimum value in that subarray contributes negatively to the range.

To solve this problem efficiently, we can leverage the concept of contributions:
1. For each element in the array, calculate how many subarrays it contributes as a maximum and as a minimum.
2. Use the contributions from the maximum and minimum values to compute the total range.

### Steps to Solve
1. **Calculate Contribution of a Number as Maximum:**
   - For a number at index `i`, determine:
     - `left`: the length of contiguous elements to the left that are less than or equal to the number at `i`.
     - `right`: the length of contiguous elements to the right that are less than the number at `i`.
   - The contribution of that element as a maximum for all the subarrays it is part of would be `nums[i] * left * right`.

2. **Calculate Contribution of a Number as Minimum:**
   - Similarly, calculate:
     - `left`: the length of contiguous elements to the left that are greater than or equal to the number at `i`.
     - `right`: the length of contiguous elements to the right that are greater than the number at `i`.
   - The contribution of that element as a minimum for all the subarrays it is part of would be `nums[i] * left * right`.

3. **Sum Contributions:**
   - Sum all contributions from maximum values and subtract the sum of contributions from minimum values to get the final answer.

### Implementation in C++

```cpp
#include <vector>
#include <stack>

class Solution {
public:
    long long sumOfSubarrayRanges(std::vector<int>& nums) {
        int n = nums.size();
        long long sum = 0;
        
        // Next and Previous Arrays
        std::vector<int> nextGreater(n), prevGreater(n), nextSmaller(n), prevSmaller(n);

        // Calculate next and previous greater indices
        std::stack<int> s;
        for (int i = 0; i < n; ++i) {
            while (!s.empty() && nums[s.top()] < nums[i]) {
                nextGreater[s.top()] = i;
                s.pop();
            }
            s.push(i);
        }
        while (!s.empty()) {
            nextGreater[s.top()] = n; // No greater element found
            s.pop();
        }

        for (int i = n-1; i >= 0; --i) {
            while (!s.empty() && nums[s.top()] <= nums[i]) {
                prevGreater[s.top()] = i;
                s.pop();
            }
            s.push(i);
        }
        while (!s.empty()) {
            prevGreater[s.top()] = -1; // No greater element found
            s.pop();
        }

        // Calculate next and previous smaller indices
        for (int i = 0; i < n; ++i) {
            while (!s.empty() && nums[s.top()] > nums[i]) {
                nextSmaller[s.top()] = i;
                s.pop();
            }
            s.push(i);
        }
        while (!s.empty()) {
            nextSmaller[s.top()] = n; // No smaller element found
            s.pop();
        }

        for (int i = n-1; i >= 0; --i) {
            while (!s.empty() && nums[s.top()] >= nums[i]) {
                prevSmaller[s.top()] = i;
                s.pop();
            }
            s.push(i);
        }
        while (!s.empty()) {
            prevSmaller[s.top()] = -1; // No smaller element found
            s.pop();
        }

        // Calculate total contribution
        for (int i = 0; i < n; ++i) {
            long long maxContrib = (i - prevGreater[i]) * (nextGreater[i] - i) * nums[i];
            long long minContrib = (i - prevSmaller[i]) * (nextSmaller[i] - i) * nums[i];
            sum += maxContrib - minContrib; // net contribution
        }

        return sum;
    }
};
```

### Explanation of the Implementation
- We use stacks to efficiently find the next and previous greater and smaller elements.
- The algorithm is linear in time complexity, O(n), since each element is pushed and popped from the stacks at most once.
- The contributions are computed with respect to their indices, and summed to produce the final range sum.
- The result is returned as a long long to handle potential overflow scenarios especially for larger inputs. 

This solution efficiently computes the required total sum of subarray ranges without explicitly generating all subarrays, making it feasible for larger input sizes.