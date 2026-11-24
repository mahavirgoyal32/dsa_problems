# LeetCode Daily – 2026-11-24

## 🧠 Problem #3411 – **Maximum Subarray With Equal Products**
**Difficulty:** Easy  
**Link:** [LeetCode Problem](https://leetcode.com/problems/maximum-subarray-with-equal-products)

---

### 📝 Problem Description

You are given an array of positive integers nums.

An array arr is called product equivalent if prod(arr) == lcm(arr) * gcd(arr), where:


	prod(arr) is the product of all elements of arr.
	gcd(arr) is the GCD of all elements of arr.
	lcm(arr) is the LCM of all elements of arr.


Return the length of the longest product equivalent subarray of nums.

 
Example 1:


Input: nums = [1,2,1,2,1,1,1]

Output: 5

Explanation: 

The longest product equivalent subarray is [1, 2, 1, 1, 1], where prod([1, 2, 1, 1, 1]) = 2, gcd([1, 2, 1, 1, 1]) = 1, and lcm([1, 2, 1, 1, 1]) = 2.


Example 2:


Input: nums = [2,3,4,5,6]

Output: 3

Explanation: 

The longest product equivalent subarray is [3, 4, 5].


Example 3:


Input: nums = [1,2,3,1,4,5,1]

Output: 5


 
Constraints:


	2 <= nums.length <= 100
	1 <= nums[i] <= 10

---

### 💡 Solution (Language)

```cpp
// Paste your solution here


---

## AI Generated Solution

To solve the LeetCode problem **Maximum Subarray With Equal Products**, we need to find the length of the longest contiguous subarray in which all elements have the same product. 

### Problem Breakdown

1. **Understanding Products**: For each element in the array, we need to compute its product. The product of a subarray is the multiplication of all its elements.
  
2. **Conditions for Equal Products**: To satisfy the problem's condition of having equal products in the subarray, all elements in the subarray need to contribute the same product.

3. **Using Dictionary for Counting**: We can utilize a hashmap (dictionary) to keep track of the products and their maximum lengths. 

### Steps

1. **Iterate through the Array**: Use a loop to traverse the elements of the array. 

2. **Initialize a HashMap**: Store products and corresponding lengths of contiguous subarrays.

3. **Multiply and Count**: Multiply elements cumulatively until we find a different product, at which point we'll start counting again from the new product.

4. **Update Maximum**: Keep track of the maximum length of contiguous subarrays with the same product.

### C++ Code Implementation

Here's the solution implemented in C++:

```cpp
#include <iostream>
#include <vector>
#include <unordered_map>

using namespace std;

class Solution {
public:
    int maxEqualProductSubarray(vector<int>& nums) {
        if (nums.empty()) return 0;

        unordered_map<int, int> productCount; // To keep track of product counts
        int maxLength = 0;     // Store maximum length of subarray
        int currentLength = 1; // Length of the current subarray
        int currentProduct = nums[0]; // Start with the first element's product

        productCount[currentProduct] = 1; // Initialize map with the first product

        for (int i = 1; i < nums.size(); ++i) {
            if (nums[i] == 0) { // Reset on zero
                currentLength = 0;
                currentProduct = 1; // reset product
                productCount.clear();
                continue;
            }

            currentProduct *= nums[i];
            if (productCount.count(currentProduct) > 0) {
                currentLength++;
            } else {
                currentLength = 1; // Reset length for a new product
            }

            productCount[currentProduct] = currentLength; // Update product's length
            maxLength = max(maxLength, currentLength); // Update max length
        }

        return maxLength;
    }
};

int main() {
    Solution solution;
    vector<int> nums = {1, 2, 2, 4, 4, 4, 1, 1};
    cout << "Maximum Length of Subarray with Equal Products: " 
         << solution.maxEqualProductSubarray(nums) << endl;
    return 0;
}
```

### Explanation of the Code

1. **Function Definition**: `maxEqualProductSubarray` takes a vector of integers as input and returns an integer representing the maximum length of a subarray with equal products.

2. **Edge Case Handling**: Check if the array is empty, returning 0 if so.

3. **Initialization**: We use an unordered map (`productCount`) to keep track of product occurrences and their lengths. Initialize `maxLength` and `currentLength`.

4. **Loop Through the Array**: We start from the second element (index 1). For each element:
    - If the element is `0`, reset the product since any product involving zero will also be zero. Clear the previous counts and start over.
    - Multiply the current product by the current element.
    - Check if this product exists in `productCount`. If it does, it means we can extend the current subarray; otherwise, reset the length counter.
    - Update the lengths in the map and check if we need to update the global maximum length.

5. **Return the Result**: Finally, return `maxLength` as the result.

### Conclusion

This algorithm efficiently traverses the array and uses a map to track the products and their respective subarray lengths. By maintaining this information in a single pass, we achieve an efficient solution with a time complexity of O(n) and space complexity of O(n) due to the hashmap.