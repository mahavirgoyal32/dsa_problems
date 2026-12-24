# LeetCode Daily – 2026-12-24

## 🧠 Problem #319 – **Bulb Switcher**
**Difficulty:** Medium  
**Link:** [LeetCode Problem](https://leetcode.com/problems/bulb-switcher)

---

### 📝 Problem Description

There are n bulbs that are initially off. You first turn on all the bulbs, then you turn off every second bulb.

On the third round, you toggle every third bulb (turning on if it&#39;s off or turning off if it&#39;s on). For the ith round, you toggle every i bulb. For the nth round, you only toggle the last bulb.

Return the number of bulbs that are on after n rounds.

 
Example 1:


Input: n = 3
Output: 1
Explanation: At first, the three bulbs are [off, off, off].
After the first round, the three bulbs are [on, on, on].
After the second round, the three bulbs are [on, off, on].
After the third round, the three bulbs are [on, off, off]. 
So you should return 1 because there is only one bulb is on.

Example 2:


Input: n = 0
Output: 0


Example 3:


Input: n = 1
Output: 1


 
Constraints:


	0 <= n <= 109

---

### 💡 Solution (Language)

```cpp
// Paste your solution here


---

## AI Generated Solution

Sure! Let's first clarify the problem statement for "Bulb Switcher."

## Problem Overview

You have `n` bulbs, initially all turned off. You need to perform `n` rounds of operations where in the i-th round you toggle the state (on/off) of every `i-th` bulb. The task is to find out how many bulbs remain on after `n` rounds.

### Explanation

For each bulb, its final state (on/off) depends on how many times it has been toggled. A bulb is toggled in each round corresponding to its positive divisors. 

For example, the bulb at position `k` is toggled:
- In the 1st round,
- In the 2nd round if `k` is even,
- In the 3rd round if `k` is divisible by 3,
- And so on...

A bulb at position `k` will stay on if it has been toggled an odd number of times. 

A number has an odd number of divisors only if it is a perfect square. This is because divisors generally come in pairs (e.g., `(1, n)`, `(2, n/2)`, etc.), but if a number is a perfect square (like `4`, which has divisors `1, 2, 4`), one of the divisors is repeated.

### Conclusion

Thus, to find how many bulbs remain on after `n` rounds, we simply need to count the perfect squares from `1` to `n`. The number of perfect squares less than or equal to `n` is `⌊√n⌋`.

### C++ Implementation

Here's the C++ solution:

```cpp
#include <iostream>
#include <cmath> // for sqrt function

class Solution {
public:
    int bulbSwitch(int n) {
        // The number of bulbs that remain on is equal to
        // the number of perfect squares <= n.
        // This is equivalent to the largest integer k such that k^2 <= n,
        // which is simply the integer part of the square root of n.
        return static_cast<int>(sqrt(n));
    }
};

int main() {
    Solution sol;
    int n = 16; // Example input
    std::cout << "Number of bulbs that remain on after " << n << " rounds: " 
              << sol.bulbSwitch(n) << std::endl; // Output should be 4 (1, 4, 9, 16)
    return 0;
}
```

### Explanation of the Code

1. **Include Necessary Headers**: `#include <cmath>` is included to use the `sqrt` function.

2. **Class Definition**: `class Solution` is defined with the required method `bulbSwitch`.

3. **Function Implementation**:
   - The function takes an integer `n` as input.
   - It computes the integer part of the square root of `n` using `sqrt(n)`, which is converted to an integer using `static_cast<int>()`.

4. **Main Function**: 
   - An instance of `Solution` is created.
   - We test the function with a sample input `n = 16`.
   - The output is printed, which should be `4`, since `1, 4, 9, 16` are the perfect squares up to `16`.

This solution runs in O(1) time and uses O(1) space, making it very efficient.