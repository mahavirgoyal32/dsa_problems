# LeetCode Daily – 2026-12-08

## 🧠 Problem #2256 – **Minimum Average Difference**
**Difficulty:** Medium  
**Link:** [LeetCode Problem](https://leetcode.com/problems/minimum-average-difference)

---

### 📝 Problem Description

You are given a 0-indexed integer array nums of length n.

The average difference of the index i is the absolute difference between the average of the first i + 1 elements of nums and the average of the last n - i - 1 elements. Both averages should be rounded down to the nearest integer.

Return the index with the minimum average difference. If there are multiple such indices, return the smallest one.

Note:


	The absolute difference of two numbers is the absolute value of their difference.
	The average of n elements is the sum of the n elements divided (integer division) by n.
	The average of 0 elements is considered to be 0.


 
Example 1:


Input: nums = [2,5,3,9,5,3]
Output: 3
Explanation:
- The average difference of index 0 is: |2 / 1 - (5 + 3 + 9 + 5 + 3) / 5| = |2 / 1 - 25 / 5| = |2 - 5| = 3.
- The average difference of index 1 is: |(2 + 5) / 2 - (3 + 9 + 5 + 3) / 4| = |7 / 2 - 20 / 4| = |3 - 5| = 2.
- The average difference of index 2 is: |(2 + 5 + 3) / 3 - (9 + 5 + 3) / 3| = |10 / 3 - 17 / 3| = |3 - 5| = 2.
- The average difference of index 3 is: |(2 + 5 + 3 + 9) / 4 - (5 + 3) / 2| = |19 / 4 - 8 / 2| = |4 - 4| = 0.
- The average difference of index 4 is: |(2 + 5 + 3 + 9 + 5) / 5 - 3 / 1| = |24 / 5 - 3 / 1| = |4 - 3| = 1.
- The average difference of index 5 is: |(2 + 5 + 3 + 9 + 5 + 3) / 6 - 0| = |27 / 6 - 0| = |4 - 0| = 4.
The average difference of index 3 is the minimum average difference so return 3.


Example 2:


Input: nums = [0]
Output: 0
Explanation:
The only index is 0 so return 0.
The average difference of index 0 is: |0 / 1 - 0| = |0 - 0| = 0.


 
Constraints:


	1 <= nums.length <= 105
	0 <= nums[i] <= 105

---

### 💡 Solution (Language)

```cpp
// Paste your solution here


---

## AI Generated Solution

Sure! The problem "Minimum Average Difference" on LeetCode requires us to find the index of the element such that the average of the elements on the left (including the element at that index) and the average of the elements on the right (excluding the element at that index) is minimized in absolute difference.

### How to approach the problem

1. **Understanding the Averages**:
   - For an index `i`, the average for the left side `[0, i]` can be calculated as the sum of the first `i+1` elements divided by `i+1`.
   - The average for the right side `[i+1, n-1]` can be calculated as the sum of the elements from `i+1` to the end divided by the count of those elements, which is `n - (i + 1)`.

2. **Edge Cases**:
   - If `i` is the last index, there are no elements on the right side. In this case, we should consider the right average as `0`.

3. **Efficient Calculation**:
   - Maintain a total sum of all elements so that the right average can be computed quickly by subtracting the left sum from this total.

### Implementation

We will use a single loop to maintain the left sum and calculate the right sum using the total sum. For each index, we will compute both averages and keep track of the minimum absolute difference and the corresponding index.

Here's a complete implementation in C++:

```cpp
#include <vector>
#include <cmath>
#include <iostream>

class Solution {
public:
    int minimumAverageDifference(std::vector<int>& nums) {
        int n = nums.size();
        long long total_sum = 0;
        for (int num : nums) {
            total_sum += num;  // Calculate the total sum
        }
        
        long long left_sum = 0;
        long long min_diff = LONG_MAX;
        int min_index = -1;

        for (int i = 0; i < n; ++i) {
            left_sum += nums[i];  // Update the left sum for the current index
            long long right_sum = total_sum - left_sum;  // Calculate right sum

            // Calculate the left average
            long long left_average = left_sum / (i + 1);
            // Calculate the right average, handle the case when i is the last index
            long long right_average = i < n - 1 ? right_sum / (n - i - 1) : 0;

            // Calculate the absolute difference between left and right average
            long long current_diff = std::abs(left_average - right_average);
            
            // If we found a smaller diff or in case of tie, we choose the smaller index
            if (current_diff < min_diff) {
                min_diff = current_diff;
                min_index = i;
            }
        }
        
        return min_index;
    }
};

int main() {
    std::vector<int> nums = {2, 5, 3, 9, 5, 3};
    Solution sol;
    std::cout << "The index with the minimum average difference is: " 
              << sol.minimumAverageDifference(nums) << std::endl;
    return 0;
}
```

### Explanation of the code:

1. **Total Sum Calculation**: We first calculate the total sum of all elements in the array.
2. **Iterate Through the Array**: We loop through each index, updating the `left_sum` which stores the sum of elements from the start of the array to the current index.
3. **Right Sum**: The right sum is calculated by subtracting the `left_sum` from the `total_sum`.
4. **Calculate Averages**: The left average and right average are computed. We handle the case where `i` is the last index by setting the right average to `0`.
5. **Minimum Difference Tracking**: We keep track of the minimum difference found and update it whenever we find a smaller one.
6. **Return the Index**: Finally, we return the index that resulted in the minimum average difference. 

This solution runs in O(n) time complexity, making it efficient even for larger input sizes.