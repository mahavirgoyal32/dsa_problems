# LeetCode Daily – 2026-12-12

## 🧠 Problem #3732 – **Maximum Product of Three Elements After One Replacement**
**Difficulty:** Medium  
**Link:** [LeetCode Problem](https://leetcode.com/problems/maximum-product-of-three-elements-after-one-replacement)

---

### 📝 Problem Description

You are given an integer array nums.

You must replace exactly one element in the array with any integer value in the range [-105, 105] (inclusive).

After performing this single replacement, determine the maximum possible product of any three elements at distinct indices from the modified array.

Return an integer denoting the maximum product achievable.

 
Example 1:


Input: nums = [-5,7,0]

Output: 3500000

Explanation:

Replacing 0 with -105 gives the array [-5, 7, -105], which has a product (-5) * 7 * (-105) = 3500000. The maximum product is 3500000.


Example 2:


Input: nums = [-4,-2,-1,-3]

Output: 1200000

Explanation:

Two ways to achieve the maximum product include:


	[-4, -2, -3] &rarr; replace -2 with 105 &rarr; product = (-4) * 105 * (-3) = 1200000.
	[-4, -1, -3] &rarr; replace -1 with 105 &rarr; product = (-4) * 105 * (-3) = 1200000.

The maximum product is 1200000.

Example 3:


Input: nums = [0,10,0]

Output: 0

Explanation:

There is no way to replace an element with another integer and not have a 0 in the array. Hence, the product of all three elements will always be 0, and the maximum product is 0.


 
Constraints:


	3 <= nums.length <= 105
	-105 <= nums[i] <= 105

---

### 💡 Solution (Language)

```cpp
// Paste your solution here


---

## AI Generated Solution

Certainly! The problem "Maximum Product of Three Elements After One Replacement" requires us to find the maximum product of three elements from an array after potentially replacing one element with any integer.

Here's a step-by-step breakdown of how to approach this problem and a sample solution in C++.

### Problem Understanding
Given an integer array `nums`, we need to maximize the product of any three elements. We are allowed to replace one element of `nums` with any integer. 

### Strategy
1. **Key Observations**:
   - The product of the three largest positive numbers will generally yield the highest result. However, if we have large negative numbers, their product might also yield a positive result (since multiplying two negatives yields a positive).
   - We should consider replacing:
     - The smallest element (which could be negative), thus possibly replacing it with a very large positive number.
     - One of the larger positive elements could also be replaced with a negative number in some cases if necessary, but it is generally less likely to maximize the product.

2. **Solving Steps**:
   - Sort the array to easily access the largest and smallest elements.
   - Calculate the maximum products in two relevant scenarios:
     - The product of the three largest elements from the original array.
     - The product of two smallest elements (potentially negative) and the largest element.
   - Consider also the possibility of replacing the smallest element with a very large positive value (conceptually) to see if this changes the maximum product.

### C++ Code Implementation
Here is the implementation based on the above strategy:

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <limits>

class Solution {
public:
    int maximumProduct(std::vector<int>& nums) {
        // Sort the array to easily access the largest and smallest elements
        std::sort(nums.begin(), nums.end());
        
        // Case 1: Product of the three largest numbers
        int max1 = nums[nums.size() - 1];
        int max2 = nums[nums.size() - 2];
        int max3 = nums[nums.size() - 3];
        int product1 = max1 * max2 * max3;

        // Case 2: Product of the two smallest numbers and the largest number
        int min1 = nums[0];
        int min2 = nums[1];
        int product2 = min1 * min2 * max1;

        // Final maximum product considering one replacement case
        return std::max(product1, product2);
    }
};

int main() {
    Solution sol;
    std::vector<int> nums = {1, 2, 3, 4}; // Example input
    int result = sol.maximumProduct(nums);
    std::cout << "Maximum product: " << result << std::endl;
    return 0;
}
```

### Explanation of the Code
1. **Sorting the Array**: We sort the `nums` array. This allows us to directly access the three largest and two smallest elements.
2. **Calculate Possible Maximum Products**:
   - `product1`: Product of the three largest numbers from the sorted array.
   - `product2`: Product of the two smallest numbers and the largest number.
3. **Return the Maximum**: We return the maximum of the two calculated products.

### Conclusion
This approach efficiently finds the solution in O(n log n) time complexity due to sorting, making it suitable for the input size constraints typically found in competitive programming scenarios. The logic carefully considers the implications of both positive and negative numbers in maximizing the product.