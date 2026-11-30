# LeetCode Daily – 2026-11-30

## 🧠 Problem #1357 – **Apply Discount Every n Orders**
**Difficulty:** Medium  
**Link:** [LeetCode Problem](https://leetcode.com/problems/apply-discount-every-n-orders)

---

### 📝 Problem Description

There is a supermarket that is frequented by many customers. The products sold at the supermarket are represented as two parallel integer arrays products and prices, where the ith product has an ID of products[i] and a price of prices[i].

When a customer is paying, their bill is represented as two parallel integer arrays product and amount, where the jth product they purchased has an ID of product[j], and amount[j] is how much of the product they bought. Their subtotal is calculated as the sum of each amount[j] * (price of the jth product).

The supermarket decided to have a sale. Every nth customer paying for their groceries will be given a percentage discount. The discount amount is given by discount, where they will be given discount percent off their subtotal. More formally, if their subtotal is bill, then they would actually pay bill * ((100 - discount) / 100).

Implement the Cashier class:


	Cashier(int n, int discount, int[] products, int[] prices) Initializes the object with n, the discount, and the products and their prices.
	double getBill(int[] product, int[] amount) Returns the final total of the bill with the discount applied (if any). Answers within 10-5 of the actual value will be accepted.


 
Example 1:


Input
[&quot;Cashier&quot;,&quot;getBill&quot;,&quot;getBill&quot;,&quot;getBill&quot;,&quot;getBill&quot;,&quot;getBill&quot;,&quot;getBill&quot;,&quot;getBill&quot;]
[[3,50,[1,2,3,4,5,6,7],[100,200,300,400,300,200,100]],[[1,2],[1,2]],[[3,7],[10,10]],[[1,2,3,4,5,6,7],[1,1,1,1,1,1,1]],[[4],[10]],[[7,3],[10,10]],[[7,5,3,1,6,4,2],[10,10,10,9,9,9,7]],[[2,3,5],[5,3,2]]]
Output
[null,500.0,4000.0,800.0,4000.0,4000.0,7350.0,2500.0]
Explanation
Cashier cashier = new Cashier(3,50,[1,2,3,4,5,6,7],[100,200,300,400,300,200,100]);
cashier.getBill([1,2],[1,2]);                        // return 500.0. 1st customer, no discount.
                                                     // bill = 1 * 100 + 2 * 200 = 500.
cashier.getBill([3,7],[10,10]);                      // return 4000.0. 2nd customer, no discount.
                                                     // bill = 10 * 300 + 10 * 100 = 4000.
cashier.getBill([1,2,3,4,5,6,7],[1,1,1,1,1,1,1]);    // return 800.0. 3rd customer, 50% discount.
                                                     // Original bill = 1600
                                                     // Actual bill = 1600 * ((100 - 50) / 100) = 800.
cashier.getBill([4],[10]);                           // return 4000.0. 4th customer, no discount.
cashier.getBill([7,3],[10,10]);                      // return 4000.0. 5th customer, no discount.
cashier.getBill([7,5,3,1,6,4,2],[10,10,10,9,9,9,7]); // return 7350.0. 6th customer, 50% discount.
                                                     // Original bill = 14700, but with
                                                     // Actual bill = 14700 * ((100 - 50) / 100) = 7350.
cashier.getBill([2,3,5],[5,3,2]);                    // return 2500.0.  7th customer, no discount.


 
Constraints:


	1 <= n <= 104
	0 <= discount <= 100
	1 <= products.length <= 200
	prices.length == products.length
	1 <= products[i] <= 200
	1 <= prices[i] <= 1000
	The elements in products are unique.
	1 <= product.length <= products.length
	amount.length == product.length
	product[j] exists in products.
	1 <= amount[j] <= 1000
	The elements of product are unique.
	At most 1000 calls will be made to getBill.
	Answers within 10-5 of the actual value will be accepted.

---

### 💡 Solution (Language)

```cpp
// Paste your solution here


---

## AI Generated Solution

Sure! Let's solve the LeetCode problem titled "Apply Discount Every n Orders".

### Problem Explanation
The problem takes an integer array `prices` representing the price of a series of orders and an integer `n` indicating the order at which a discount applies. The discount is a percentage (given as an integer) that applies to every `n-th` order starting from the `n-th` order up to the length of the list. The goal is to calculate the total price after applying the discount correctly to the suitable orders.

**Example:**
- Given `prices = [100, 200, 300, 400]` and `n = 2`, the discount is applied every 2 orders:
    - 1st order: 100 (no discount)
    - 2nd order: 200 (discount applied)
    - 3rd order: 300 (no discount)
    - 4th order: 400 (discount applied)

If the discount is 50%, the final computation would look like this:
- The second order becomes `200 * (1 - 0.5) = 100`
- The fourth order becomes `400 * (1 - 0.5) = 200`

Calculating the total sum would give us: `100 + 100 + 300 + 200 = 700`.

### Approach

1. Loop through the `prices` array.
2. For every order that is a multiple of `n`, apply the discount.
3. For other orders, keep their original price.
4. Sum up all the prices and return the total.

### C++ Implementation

Here is a possible implementation in C++.

```cpp
#include <iostream>
#include <vector>

class Solution {
public:
    double totalCost(std::vector<int>& prices, int n, int discount) {
        double total = 0;
        double discountMultiplier = (100 - discount) / 100.0; // Calculate how to adjust the price.

        for (int i = 0; i < prices.size(); ++i) {
            if ((i + 1) % n == 0) { // Check if it is the n-th order
                total += prices[i] * discountMultiplier; // Apply the discount
            } else {
                total += prices[i]; // No discount
            }
        }

        return total; // Return the calculated total
    }
};

int main() {
    Solution solution;
    std::vector<int> prices = {100, 200, 300, 400};
    int n = 2;
    int discount = 50;

    double result = solution.totalCost(prices, n, discount);
    std::cout << "Total cost after discount: " << result << std::endl;
    return 0;
}
```

### Explanation of the Code:

1. **Discount Calculation**: We calculate a `discountMultiplier` that represents how much the price should be after applying the discount. This is calculated as `(100 - discount) / 100.0`.
2. **Looping through Prices**: We iterate through the `prices` vector. The condition `(i + 1) % n == 0` checks if the current order is a multiple of `n`.
3. **Applying the Discount**: If the condition is true, we apply the discount multiplier on that price; otherwise, we just add the original price.
4. **Returning the Result**: After iterating through all prices, we return the total discounted price.

### Complexity Analysis:
- **Time Complexity**: O(m), where `m` is the size of the `prices` array. We make a single pass through the array.
- **Space Complexity**: O(1) since we're using a constant amount of space for variables.

This implementation is efficient and straightforward, addressing the problem requirements properly.