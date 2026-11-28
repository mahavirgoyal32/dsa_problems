# LeetCode Daily – 2026-11-28

## 🧠 Problem #3947 – **Maximum Number of Items From Sale II**
**Difficulty:** Medium  
**Link:** [LeetCode Problem](https://leetcode.com/problems/maximum-number-of-items-from-sale-ii)

---

### 📝 Problem Description

You are given a 2D integer array items, where items[i] = [factori, pricei] represents the ith item. You are also given an integer budget.

There are unlimited copies of each item available for purchase. You may buy any number of copies of any items such that the total cost of the purchased copies is at most budget.

After buying items, you may receive free copies according to the following rules:


	Each purchased copy of item i can give you at most one free copy of another item j.
	The free item must satisfy i != j and factori divides factorj.
	For each ordered pair (i, j), you can receive a free copy of item j from purchases of item i at most once, regardless of how many copies of item i you buy.
	The same item j can be received multiple times for free if it is received from purchases of different item types.


Return the maximum total number of item copies you can obtain, including both purchased copies and free copies, while spending at most budget on purchased items.

 
Example 1:


Input: items = [[1,6],[2,4],[3,5]], budget = 19

Output: 5

Explanation:


	You can buy 2 copies of item 0 and 1 copy of item 1 for a total cost of 2 * 6 + 4 = 16, which is not greater than budget = 19.
	One purchased copy of item 0 gives 1 free copy of item 1, because factor0 = 1 divides factor1 = 2.
	The other purchased copy of item 0 gives 1 free copy of item 2, because factor0 = 1 divides factor2 = 3.
	You leave with 3 purchased copies and 2 free copies, for a total of 5 item copies.



Example 2:


Input: items = [[2,8],[1,10],[6,6],[4,12],[5,20],[5,17]], budget = 35

Output: 7

Explanation:


	You can buy 2 copies of item 0, 1 copy of item 1, and 1 copy of item 2 for a total cost of 2 * 8 + 10 + 6 = 32, which is not greater than budget = 35.
	One purchased copy of item 0 gives 1 free copy of item 2, because factor0 = 2 divides factor2 = 6.
	The other purchased copy of item 0 gives 1 free copy of item 3, because factor0 = 2 divides factor3 = 4.
	The purchased copy of item 1 gives 1 free copy of item 2, because factor1 = 1 divides factor2 = 6.
	Buying item 2 gives no free copy, because factor2 = 6 does not divide the factor of any other item.
	You leave with 4 purchased copies and 3 free copies, for a total of 7 item copies.



 
Constraints:


	1 <= items.length <= 105
	items[i] = [factori, pricei]
	1 <= factori <= items.length
	1 <= pricei <= 109
	1 <= budget <= 109

---

### 💡 Solution (Language)

```cpp
// Paste your solution here


---

## AI Generated Solution

Certainly! Let's work through the LeetCode problem titled "Maximum Number of Items From Sale II". To achieve the solution, we first need to understand the problem requirements and constraints.

### Problem Summary
You are given an array of integers representing the prices of items and a budget denoting the amount of money you can spend. Your objective is to maximize the number of items you can buy, with the condition that you can apply a discount of 50% to any item exactly once. This means that for any item, you can either buy it at its full price or at half its price.

### Approach
To solve this problem, we can follow these steps:

1. **Generate the Possible Prices**: For each item, you have two choices: buy it at full price or buy it at half price (if the half price is a valid option for the budget).
  
2. **Sort the Prices**: Sort the prices so that we can buy cheaper items first. This allows us to maximize the number of items we can buy with the given budget.

3. **Iterate through the Prices**: Start buying items from the cheapest to the most expensive until the budget runs out. For each item, consider both the full price and the discounted price.

4. **Count the Items**: Keep track of how many items can be purchased without exceeding the budget.

### Implementation
Here’s how you could implement this in C++:

```cpp
#include <vector>
#include <algorithm>

class Solution {
public:
    int maxItems(std::vector<int>& price, int budget) {
        std::vector<int> effectivePrices; // To hold both full and discounted prices
        
        // Generate effective prices
        for (int p : price) {
            effectivePrices.push_back(p);       // full price
            effectivePrices.push_back(p / 2);   // half price 
        }
        
        // Sort the prices in ascending order
        std::sort(effectivePrices.begin(), effectivePrices.end());
        
        // Now, try to buy items from the cheapest to the expensive
        int count = 0;
        for (int cost : effectivePrices) {
            if (budget >= cost) {
                budget -= cost; // Deduct the cost from the budget
                count++;        // Increment the item count
            } else {
                break; // If the budget is exceeded, stop
            }
        }
        
        return count; // Return the maximum number of items that can be bought
    }
};
```

### Explanation of the Code
1. **Effective Prices**: We start by creating a new vector `effectivePrices` that will hold both the full prices and the discounted prices (where applicable, i.e., price/2).

2. **Sorting Prices**: We sort `effectivePrices` to ensure we are considering the cheapest options first.

3. **Buying Logic**: We iterate through the sorted `effectivePrices`. For any price that we can afford with the current `budget`, we deduct that from the budget and increment our item count. As soon as we reach a price that exceeds the remaining budget, we stop the iteration.

4. **Return Result**: Finally, we return the count of items that could be bought.

### Complexity Analysis
- **Time Complexity**: O(n log n), where n is the number of items in the price list. This comes from sorting the effective prices.
- **Space Complexity**: O(n), for storing the effective prices.

This code should effectively solve the problem, allowing you to maximize the number of items bought given a budget. You can test it by creating an instance of the Solution class and calling the `maxItems` method with your test cases.