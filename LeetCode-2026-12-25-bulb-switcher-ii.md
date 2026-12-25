# LeetCode Daily – 2026-12-25

## 🧠 Problem #672 – **Bulb Switcher II**
**Difficulty:** Medium  
**Link:** [LeetCode Problem](https://leetcode.com/problems/bulb-switcher-ii)

---

### 📝 Problem Description

There is a room with n bulbs labeled from 1 to n that all are turned on initially, and four buttons on the wall. Each of the four buttons has a different functionality where:


	Button 1: Flips the status of all the bulbs.
	Button 2: Flips the status of all the bulbs with even labels (i.e., 2, 4, ...).
	Button 3: Flips the status of all the bulbs with odd labels (i.e., 1, 3, ...).
	Button 4: Flips the status of all the bulbs with a label j = 3k + 1 where k = 0, 1, 2, ... (i.e., 1, 4, 7, 10, ...).


You must make exactly presses button presses in total. For each press, you may pick any of the four buttons to press.

Given the two integers n and presses, return the number of different possible statuses after performing all presses button presses.

 
Example 1:


Input: n = 1, presses = 1
Output: 2
Explanation: Status can be:
- [off] by pressing button 1
- [on] by pressing button 2


Example 2:


Input: n = 2, presses = 1
Output: 3
Explanation: Status can be:
- [off, off] by pressing button 1
- [on, off] by pressing button 2
- [off, on] by pressing button 3


Example 3:


Input: n = 3, presses = 1
Output: 4
Explanation: Status can be:
- [off, off, off] by pressing button 1
- [on, off, on] by pressing button 2
- [off, on, off] by pressing button 3
- [off, on, on] by pressing button 4


 
Constraints:


	1 <= n <= 1000
	0 <= presses <= 1000

---

### 💡 Solution (Language)

```cpp
// Paste your solution here


---

## AI Generated Solution

Sure! The "Bulb Switcher II" problem consists of a scenario where you initially have a number of bulbs, all turned off. You wish to switch the state of the bulbs based on a series of operations. Here's a step-by-step explanation of the problem and how to solve it, followed by the C++ code.

### Problem Explanation

You're given `n` bulbs (numbered from 1 to n) that are initially off. You perform `k` operations, where each operation can either switch a specific number of bulbs from on to off or vice versa.

Two types of operations can be made:
1. For `i` in [1, n]: Turn on bulb `i` if it is now off.
2. For `j` in [1,n]: Turn off bulb `j` if it is now on.

However, the operations are not necessarily in a fixed sequence, and you must optimize to find out what the final state of the bulbs (on/off) might look like after performing exactly `k` operations.

### Key Insights

1. **Odd and Even Operations**: 
   - If `k = 0`, all bulbs remain off.
   - If `k` is odd, the bulbs will end up in a state where they can have alternating patterns (one way it might look is that every other bulb is on).
   - If `k` is even, every bulb will remain off.
  
2. **Final State**:
   - **For even `k`**: All bulbs will remain off.
   - **For odd `k`**: The bulbs can represent a pattern based on `n`.

3. **Choosing Bulbs**:
   - We need to determine if we can have one or multiple bulbs switch on based on the odd/even condition of `k`.

### Solution

Given the insights above, let's create a function that determines the final state of the bulbs based on `n` and `k`.

Here's a simple implementation in C++:

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

using namespace std;

class Solution {
public:
    vector<int> flipLights(int n, int k) {
        if (k == 0) return {0}; // All OFF
        
        set<vector<int>> states;
        
        // Generate all combinations based on the number of bulbs and operations
        for (int i = 0; i < (1 << 4); i++) { // There are 4 possible patterns
            int count = __builtin_popcount(i); // Count how many bits are set
            if (count <= k) {
                vector<int> bulbState(4, 0);
                if (i & 1) bulbState[0] = 1; // All ON
                if (i & 2) bulbState[1] = 1; // Odd ON
                if (i & 4) bulbState[2] = 1; // Even ON
                if (i & 8) bulbState[3] = 1; // n - 1 ON
                if (count % 2 == k % 2) // Check parity
                    states.insert(bulbState);
            }
        }
        
        vector<int> result;
        for (auto state : states) {
            int bulbCount = 0;
            for (int j = 0; j < state.size(); j++) {
                bulbCount += state[j];
            }
            result.push_back(bulbCount);
        }
        sort(result.begin(), result.end());
        return result;
    }
};

int main() {
    Solution sol;
    int n = 3; // Number of bulbs
    int k = 2; // Number of operations
    vector<int> result = sol.flipLights(n, k);
    for (int r : result) {
        cout << r << " ";
    }
    return 0;
}
```

### Explanation of the Code

1. **Input Parameters**: `n` is the number of bulbs, and `k` is the number of operations performed.
2. **Edge Case Handling**: If `k` is `0`, immediately return an array with `0` because all bulbs would be off.
3. **State Generation**:
   - Use bit manipulation to iterate over all combinations of bulb states (up to 4 patterns due to bulb switching rules).
   - Count the number of bulbs on/off following the rules dictated by `k`, and only keep states that can be achieved with those `k` operations.
4. **Count Active Bulbs**: For all generated states, count how many bulbs are activated and collect them in a result vector.
5. **Output**: The result vector is sorted and returned.

This gives you an efficient solution to find out the final configuration of bulbs after a certain number of operations.