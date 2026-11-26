# LeetCode Daily – 2026-11-26

## 🧠 Problem #3360 – **Stone Removal Game**
**Difficulty:** Easy  
**Link:** [LeetCode Problem](https://leetcode.com/problems/stone-removal-game)

---

### 📝 Problem Description

Alice and Bob are playing a game where they take turns removing stones from a pile, with Alice going first.


	Alice starts by removing exactly 10 stones on her first turn.
	For each subsequent turn, each player removes exactly 1 fewer stone than the previous opponent.


The player who cannot make a move loses the game.

Given a positive integer n, return true if Alice wins the game and false otherwise.

 
Example 1:


Input: n = 12

Output: true

Explanation:


	Alice removes 10 stones on her first turn, leaving 2 stones for Bob.
	Bob cannot remove 9 stones, so Alice wins.



Example 2:


Input: n = 1

Output: false

Explanation:


	Alice cannot remove 10 stones, so Alice loses.



 
Constraints:


	1 <= n <= 50

---

### 💡 Solution (Language)

```cpp
// Paste your solution here


---

## AI Generated Solution

Certainly! Let's solve the LeetCode problem "Stone Removal Game".

### Problem Explanation

In the Stone Removal Game, you are given a list of stones, and two players take turns removing stones according to the following rules:

1. At each turn, a player can remove any one stone from the list.
2. However, the chosen stone must be of a different value than the last removed stone. (This means if the last stone removed was of value `x`, the next stone removed must not be `x`.)

The goal is to determine if you can win the game given that both players play optimally.

### Key Insight

The game can be restated in terms of the total number of unique stones. The essential point is that the player who goes first has a strategic advantage if there is an odd number of unique stone values.

- If the number of unique stones is odd, the first player can always force a win.
- If the number of unique stones is even, the second player can force a win.

### Implementation

The solution involves counting the number of unique stones and checking whether that count is odd or even.

Here’s the C++ code to implement this logic:

```cpp
#include <vector>
#include <unordered_set>

class Solution {
public:
    bool stoneGameIX(std::vector<int>& stones) {
        std::unordered_set<int> uniqueStones(stones.begin(), stones.end());
        int uniqueCount = uniqueStones.size();
        
        // Check if the number of unique stones is odd
        return (uniqueCount % 2 == 1);
    }
};
```

### Explanation of the Code:

1. **Include Headers**: We include necessary headers for `vector` and `unordered_set`.

2. **Class Declaration**: Define a class `Solution` and the function `stoneGameIX` that takes a vector of integers representing the stones.

3. **Count Unique Stones**:
    - We create an `unordered_set` from the stones. The `unordered_set` automatically takes care of duplicates, allowing us to easily find the count of unique stone values.
    - The size of this set gives us the number of unique stone values.

4. **Return Result**:
    - We check if `uniqueCount` is odd using the modulo operator. If it is odd (`uniqueCount % 2 == 1`), we return `true`, indicating the first player can win. If it's even, we return `false`.

### Complexity

- **Time Complexity**: O(n), where n is the number of stones. This is due to the need to iterate through the list to populate the unordered set.
  
- **Space Complexity**: O(k), where k is the number of unique stone types, because we are storing these in an unordered set.

This solution uses the properties of the game efficiently and can determine the winner based on the count of unique stone values in linear time.