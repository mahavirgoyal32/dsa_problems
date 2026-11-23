# LeetCode Daily – 2026-11-23

## 🧠 Problem #1352 – **Product of the Last K Numbers**
**Difficulty:** Medium  
**Link:** [LeetCode Problem](https://leetcode.com/problems/product-of-the-last-k-numbers)

---

### 📝 Problem Description

Design an algorithm that accepts a stream of integers and retrieves the product of the last k integers of the stream.

Implement the ProductOfNumbers class:


	ProductOfNumbers() Initializes the object with an empty stream.
	void add(int num) Appends the integer num to the stream.
	int getProduct(int k) Returns the product of the last k numbers in the current list. You can assume that always the current list has at least k numbers.


The test cases are generated so that, at any time, the product of any contiguous sequence of numbers will fit into a single 32-bit integer without overflowing.

 
Example:


Input
[&quot;ProductOfNumbers&quot;,&quot;add&quot;,&quot;add&quot;,&quot;add&quot;,&quot;add&quot;,&quot;add&quot;,&quot;getProduct&quot;,&quot;getProduct&quot;,&quot;getProduct&quot;,&quot;add&quot;,&quot;getProduct&quot;]
[[],[3],[0],[2],[5],[4],[2],[3],[4],[8],[2]]

Output
[null,null,null,null,null,null,20,40,0,null,32]

Explanation
ProductOfNumbers productOfNumbers = new ProductOfNumbers();
productOfNumbers.add(3);        // [3]
productOfNumbers.add(0);        // [3,0]
productOfNumbers.add(2);        // [3,0,2]
productOfNumbers.add(5);        // [3,0,2,5]
productOfNumbers.add(4);        // [3,0,2,5,4]
productOfNumbers.getProduct(2); // return 20. The product of the last 2 numbers is 5 * 4 = 20
productOfNumbers.getProduct(3); // return 40. The product of the last 3 numbers is 2 * 5 * 4 = 40
productOfNumbers.getProduct(4); // return 0. The product of the last 4 numbers is 0 * 2 * 5 * 4 = 0
productOfNumbers.add(8);        // [3,0,2,5,4,8]
productOfNumbers.getProduct(2); // return 32. The product of the last 2 numbers is 4 * 8 = 32 


 
Constraints:


	0 <= num <= 100
	1 <= k <= 4 * 104
	At most 4 * 104 calls will be made to add and getProduct.
	The product of the stream at any point in time will fit in a 32-bit integer.


 
Follow-up: Can you implement both GetProduct and Add to work in O(1) time complexity instead of O(k) time complexity?

---

### 💡 Solution (Language)

```cpp
// Paste your solution here


---

## AI Generated Solution

Certainly! Let's break down the problem statement and understand it step by step.

### Problem Definition

You are required to design a class `ProductOfNumbers` that supports the following operations:

1. **add(int num)**: This method will add a number `num` to an internal list. If `num` is zero, you should clear the internal list as it signifies that no further products can be computed after that.

2. **getProduct(int k)**: This method returns the product of the last `k` numbers added. If `k` exceeds the number of numbers that have been added, return `0`.

### Design Insights

1. **Handling Zero**: Since if we encounter a zero in the input stream, we must clear the list, we need to maintain a vector to hold the numbers as they are added. We can clear this vector whenever a zero is added.

2. **Efficient Product Calculation**: To avoid repeated multiplication, which could lead to performance issues, we can maintain a cumulative product to make it efficient while calculating the products for the last `k` numbers.

3. **Edge Cases**: We need to handle cases where `k` is greater than the count of numbers added to return `0` appropriately.

### Implementation

Let's implement the above logic in a C++ class:

```cpp
#include <vector>

class ProductOfNumbers {
private:
    std::vector<int> numbers; // To store the added numbers

public:
    // Constructor to initialize the vector
    ProductOfNumbers() {}

    void add(int num) {
        if (num == 0) {
            // Clear the numbers vector if num is zero
            numbers.clear();
        } else {
            // Add the number to the list
            numbers.push_back(num);
        }
    }

    int getProduct(int k) {
        // Check if we have enough numbers to calculate the product
        if (k > numbers.size()) {
            return 0; // Not enough numbers
        }

        long long product = 1;
        // Calculate the product of the last k numbers
        for (int i = numbers.size() - k; i < numbers.size(); ++i) {
            product *= numbers[i];
        }
        
        return product;
    }
};
```

### Explanation of the Code

1. **Data Structure**: We use a `std::vector<int>` called `numbers` to store the elements as they are added.

2. **add(int num)**: 
   - If `num` is zero, clear the `numbers` vector.
   - If it’s a non-zero number, append it to the `numbers`.

3. **getProduct(int k)**:
   - First, we check if `k` is larger than the size of the `numbers` vector. If it is, return `0`, since we cannot compute a product.
   - We calculate the product of the last `k` elements by iterating from the index `numbers.size() - k` to `numbers.size() - 1` and multiplying these values together. This way, we only touch the relevant elements.

### Complexity

- **Time Complexity**: 
  - `add` operation: O(1) (amortized) since we may only clear the list which is O(n) but that does not happen frequently.
  - `getProduct` operation: O(k), since we loop through the last `k` elements.

- **Space Complexity**: O(n), where `n` is the number of elements added into the `ProductOfNumbers` class.

This design should meet the problem requirements and efficiently provide the required functionalities.