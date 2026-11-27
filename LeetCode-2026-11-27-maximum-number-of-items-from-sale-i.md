# LeetCode Daily – 2026-11-27

## 🧠 Problem #3946 – **Maximum Number of Items From Sale I**
**Difficulty:** Medium  
**Link:** [LeetCode Problem](https://leetcode.com/problems/maximum-number-of-items-from-sale-i)

---

### 📝 Problem Description

You are given a 2D integer array items, where items[i] = [factori, pricei] represents the ith item. You are also given an integer budget.

There are unlimited copies of each item available for purchase.You may buy any number of copies of any items such that the total cost of the purchased copies is at most budget.

After buying items, you may receive free copies according to the following rules:


	For each item i that you bought at least one copy of, you receive one free copy of every item j such that j != i and factori divides factorj.
	Buying multiple copies of the same item i does not give additional free copies through item i.
	The same item j can be received multiple times for free if it is received from purchases of different item types.


Return the maximum total number of item copies you can obtain, including both purchased copies and free copies, while spending at most budget on purchased items.

 
Example 1:


Input: items = [[6,2],[2,6],[3,4]], budget = 9

Output: 4

Explanation:


	You can buy 2 copies of item 0 and 1 copy of item 2 for a total cost of 2 * 2 + 4 = 8, which is not greater than budget = 9.
	Buying item 2 gives 1 free copy of item 0, because factor2 = 3 divides factor0 = 6.
	You leave with 3 purchased copies and 1 free copy, for a total of 4 item copies.



Example 2:


Input: items = [[2,4],[3,2],[4,1],[6,4],[12,4]], budget = 8

Output: 10

Explanation:


	You can buy 1 copy of item 0, 1 copy of item 1, and 2 copies of item 2 for a total cost of 4 + 2 + 2 * 1 = 8.
	Buying item 0 gives 1 free copy of items 2, 3, and 4.
	Buying item 1 gives 1 free copy of items 3 and 4.
	Buying item 2 gives 1 free copy of item 4.
	Thus, you receive 6 free copies. You leave with 4 purchased copies and 6 free copies, for a total of 10 item copies.



 
Constraints:


	1 <= items.length <= 1000
	items[i] = [factori, pricei]
	1 <= factori, pricei <= 1500
	1 <= budget <= 1500

---

### 💡 Solution (Language)

```cpp
// Paste your solution here


---

## AI Generated Solution

Sure! Let's walk through the LeetCode problem titled "Maximum Number of Items From Sale I" with an explanation and a C++ solution.

## Problem Description

You are given two integers:

- `items`: The number of items in stock.
- `price`: The price of each item.
- `money`: The total money you have available to spend.
- `discount`: The discount you can apply to a subset of the items.

The goal is to determine the **maximum number of items** you can buy if you can buy up to a maximum of `discounted_items` items at a discount and the remaining items at their original price.

To summarize, the logic required is:

1. First, calculate how many items can be bought at the original price until either you run out of money or items.
2. Then, check if there’s money left to buy any discounted items, subtracting the amount spent on the original items.
3. Finally, see if you can afford to buy additional items at the discounted price with the remaining funds.

## Solution Approach

1. **Calculate Maximum Items at Original Price**:
   - Determine the maximum number of items that can be bought at the original price until we run out of money or items.
  
2. **Calculate Remaining Money**:
   - Calculate how much money is left after buying those items.

3. **Calculate Discounted Items**:
   - Determine how many items you can buy with the remaining money at the discounted price, limited by how many items remain.

4. **Combine Results**:
   - The total number of items bought is the sum of the items purchased at the original price and the discounted items.

### Complexity Analysis
- **Time Complexity**: O(1). The operations involved are constant time calculations.
- **Space Complexity**: O(1). We are not using any extra space dependent on the input size.

### C++ Code

Here’s how you can implement this logic in C++:

```cpp
class Solution {
public:
    int maximumItems(int items, int price, int money, int discount, int discounted_items) {
        // Maximum items that can be bought at full price
        int maxFullPriceItems = min(items, money / price);
        int remainingMoney = money - maxFullPriceItems * price;

        if (remainingMoney <= 0) {
            return maxFullPriceItems; // No money left for discounted items
        }
        
        // Maximum discounted items that can be bought with remaining money
        int maxDiscountedPriceItems = remainingMoney / (price - discount);
        int actualDiscountedItems = min(discounted_items, items - maxFullPriceItems); // Limit by available items

        // Combine items bought at full price and discounted price
        return maxFullPriceItems + min(maxDiscountedPriceItems, actualDiscountedItems);
    }
};
```

### Explanation of the Code

1. **Calculating `maxFullPriceItems`**: 
   - We use `min(items, money / price)` to fetch the maximum number of items that can be bought at full price based on available items and total money.

2. **Calculating `remainingMoney`**: 
   - This is calculated by subtracting the amount spent on full-priced items from the total money.

3. **Checking Remaining Money**:
   - If there is no remaining money (`remainingMoney <= 0`), we return the number of full-priced items bought, as no more purchases can be made.

4. **Calculating Discounted Items**: 
   - Compute how many additional items can be bought at the discounted price using the remaining money.

5. **Ensuring Discounts Are Limited by Available Items**: 
   - We calculate how many discounted items can be bought but limit it by the number of items left after full-priced purchases.

6. **Return the Total**: 
   - The total items bought from both the full price and discounted prices are summed and returned.

Feel free to ask if you need further elaboration on any part!