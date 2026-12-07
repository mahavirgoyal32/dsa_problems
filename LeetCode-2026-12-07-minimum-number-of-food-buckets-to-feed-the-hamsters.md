# LeetCode Daily – 2026-12-07

## 🧠 Problem #2086 – **Minimum Number of Food Buckets to Feed the Hamsters**
**Difficulty:** Medium  
**Link:** [LeetCode Problem](https://leetcode.com/problems/minimum-number-of-food-buckets-to-feed-the-hamsters)

---

### 📝 Problem Description

You are given a 0-indexed string hamsters where hamsters[i] is either:


	&#39;H&#39; indicating that there is a hamster at index i, or
	&#39;.&#39; indicating that index i is empty.


You will add some number of food buckets at the empty indices in order to feed the hamsters. A hamster can be fed if there is at least one food bucket to its left or to its right. More formally, a hamster at index i can be fed if you place a food bucket at index i - 1 and/or at index i + 1.

Return the minimum number of food buckets you should place at empty indices to feed all the hamsters or -1 if it is impossible to feed all of them.

 
Example 1:


Input: hamsters = &quot;H..H&quot;
Output: 2
Explanation: We place two food buckets at indices 1 and 2.
It can be shown that if we place only one food bucket, one of the hamsters will not be fed.


Example 2:


Input: hamsters = &quot;.H.H.&quot;
Output: 1
Explanation: We place one food bucket at index 2.


Example 3:


Input: hamsters = &quot;.HHH.&quot;
Output: -1
Explanation: If we place a food bucket at every empty index as shown, the hamster at index 2 will not be able to eat.


 
Constraints:


	1 <= hamsters.length <= 105
	hamsters[i] is either&#39;H&#39; or &#39;.&#39;.

---

### 💡 Solution (Language)

```cpp
// Paste your solution here


---

## AI Generated Solution

Let's solve the problem "Minimum Number of Food Buckets to Feed the Hamsters" from LeetCode. To understand how to approach the problem and provide an efficient solution, let's break everything down into manageable steps.

### Problem Understanding

In this problem, we have a string (representing hamsters) where each character can either be 'H' (hamster) or 'F' (food bucket). The goal is to determine the minimum number of food buckets needed such that every hamster has enough food to be fed. 

The rules for placing food are:
- Any 'H' that is adjacent to another 'H' requires at least one 'F' between them.
- We can’t place two 'F' buckets adjacent to each other.

### Key Observations

1. Every time there’s a hamster ('H'), we need to ensure that there’s food ('F') available between hamsters. If two 'H's are adjacent, we must put an 'F' between them.
2. The optimal strategy is to place the food right next to hamsters where it is required, while also ensuring not to violate the constraints of keeping 'F's apart.

### Approach

1. We'll iterate through the string and whenever we encounter an 'H':
   - If the previous character was 'H', we can count an additional food bucket because two adjacent 'H's require separation.
   - If the previous character was 'F', then we can move to the next character.
   - If the previous character is not 'F', place an 'F' after the current 'H'.
   
2. Count the required food buckets based on the placements.

### Implementation

Here's the C++ code that represents the above logic:

```cpp
#include <iostream>
#include <string>

class Solution {
public:
    int minFoodBuckets(std::string hamsters) {
        int n = hamsters.size();
        int foodBuckets = 0;
        
        for (int i = 0; i < n; ++i) {
            if (hamsters[i] == 'H') {
                // Count the food needed for the current 'H'
                foodBuckets++; // Assume we will place one food
                
                // If the next character is also 'H', we increment foodBuckets
                // and we also skip this 'H' since it's handled with the food bucket already
                if (i + 1 < n && hamsters[i + 1] == 'H') {
                    foodBuckets++; // Another food bucket needed
                    i++; // skip the next 'H' as it is already accounted for
                }
            }
        }
        
        return foodBuckets;
    }
};

int main() {
    Solution solution;
    std::string hamsters = "HHFFH";
    int result = solution.minFoodBuckets(hamsters);
    std::cout << "Minimum number of food buckets: " << result << std::endl;
    return 0;
}
```

### Explanation of the Code:

1. We define a `Solution` class with a method `minFoodBuckets` that takes a string as input.
2. We initialize `foodBuckets` to zero and loop through each character in the input string.
3. Whenever we encounter 'H':
   - We assume we will need one food bucket.
   - If the next character is another 'H', we place another food bucket and skip the next 'H' to prevent double counting.
4. The final count of `foodBuckets` will give us the minimum number of food buckets needed.
5. We can test this in the main function by creating an instance of `Solution`, calling the method with some input, and printing the output.

### Time Complexity

This solution runs in O(n), where n is the length of the input string, making it efficient and fit for this task. It only requires a single pass through the input. 

### Space Complexity

The space complexity is O(1) since we're not using any additional data structures that scale with input size, and only a couple of integer variables are used.

This solution is both concise and effective for solving the problem as stated.