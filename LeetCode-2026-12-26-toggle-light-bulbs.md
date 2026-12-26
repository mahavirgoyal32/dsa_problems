# LeetCode Daily – 2026-12-26

## 🧠 Problem #3842 – **Toggle Light Bulbs**
**Difficulty:** Easy  
**Link:** [LeetCode Problem](https://leetcode.com/problems/toggle-light-bulbs)

---

### 📝 Problem Description

You are given an array bulbs of integers between 1 and 100.

There are 100 light bulbs numbered from 1 to 100. All of them are switched off initially.

For each element bulbs[i] in the array bulbs:


	If the bulbs[i]th light bulb is currently off, switch it on.
	Otherwise, switch it off.


Return the list of integers denoting the light bulbs that are on in the end, sorted in ascending order. If no bulb is on, return an empty list.

 
Example 1:


Input: bulbs = [10,30,20,10]

Output: [20,30]

Explanation:


	The bulbs[0] = 10th light bulb is currently off. We switch it on.
	The bulbs[1] = 30th light bulb is currently off. We switch it on.
	The bulbs[2] = 20th light bulb is currently off. We switch it on.
	The bulbs[3] = 10th light bulb is currently on. We switch it off.
	In the end, the 20th and the 30th light bulbs are on.



Example 2:


Input: bulbs = [100,100]

Output: []

Explanation:


	The bulbs[0] = 100th light bulb is currently off. We switch it on.
	The bulbs[1] = 100th light bulb is currently on. We switch it off.
	In the end, no light bulb is on.



 
Constraints:


	1 <= bulbs.length <= 100
	1 <= bulbs[i] <= 100

---

### 💡 Solution (Language)

```cpp
// Paste your solution here


---

## AI Generated Solution

Sure! The problem "Toggle Light Bulbs" is an easy difficulty level problem on LeetCode where you need to determine the final state of n light bulbs after a series of toggle operations. Let's break down the problem and how to approach it step by step.

### Problem Explanation

You start with `n` light bulbs that are initially off. You perform a series of toggle operations based on the positions given in an array:

1. Each bulb can be toggled on (1) or off (0).
2. The toggles indicate which bulb (indexed from 1 to n) should be toggled.

### Input
- An integer `n` representing the number of light bulbs.
- An array of integers `toggle` representing the positions of the bulbs that will be toggled.

### Output
- The total number of bulbs that remain on after all the toggles.

### Observations
1. Each bulb can be toggled multiple times.
2. A bulb ends up being ON only if it is toggled an odd number of times.
3. If the count of toggles for a bulb is odd, it remains ON; if even, it will be OFF.

### Approach
1. **Count Toggles**: We can use a simple array to keep track of how many times each bulb is toggled.
2. **Iterate through the toggle positions**: For each toggle position, increase the count for that bulb.
3. **Count the ON bulbs**: After processing all toggles, count how many bulbs have an odd count.

### Implementation in C++
Here's how to implement the solution in C++:

```cpp
#include <vector>
#include <iostream>

using namespace std;

class Solution {
public:
    int toggleBulbs(int n, vector<int>& toggle) {
        vector<int> bulbs(n + 1, 0); // Create a zero-based index array for n bulbs
        
        // Count toggles
        for (int pos : toggle) {
            bulbs[pos]++; // Increment the count for the toggled bulb
        }
        
        int countOn = 0;
        // Count bulbs that are ON (odd number of toggles)
        for (int i = 1; i <= n; i++) {
            if (bulbs[i] % 2 == 1) { // Check if the number of toggles is odd
                countOn++;
            }
        }
        
        return countOn; // Return the count of bulbs that are ON
    }
};

int main() {
    Solution solution;
    int n = 5;
    vector<int> toggle = {1, 2, 3, 2, 1}; // Example toggle input
    cout << "Number of bulbs ON: " << solution.toggleBulbs(n, toggle) << endl;
    
    return 0;
}
```

### Explanation of the Code:
1. **Data Structure**: We use a vector `bulbs` to keep count of how many times each bulb has been toggled. We initialize it with zeros (size `n+1` to account for 1-based indexing).
2. **Toggling**: For each position in the `toggle` array, we increment the corresponding index in the `bulbs` vector.
3. **Counting ON bulbs**: We check each bulb in `bulbs` and count how many have been toggled an odd number of times. 
4. **Output**: Finally, the number of bulbs that are ON is returned.

### Complexity Analysis
- **Time Complexity**: O(T + n), where T is the number of toggle operations. This includes the time to process toggles and the time to count the final states.
- **Space Complexity**: O(n) for the bulbs array.

This implementation will efficiently solve the problem and provides a clear way to understand the toggling mechanism for light bulbs!