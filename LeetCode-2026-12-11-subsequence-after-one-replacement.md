# LeetCode Daily – 2026-12-11

## 🧠 Problem #3983 – **Subsequence After One Replacement**
**Difficulty:** Medium  
**Link:** [LeetCode Problem](https://leetcode.com/problems/subsequence-after-one-replacement)

---

### 📝 Problem Description

You are given two strings s and t consisting of lowercase English letters.

You may choose at most one index in s and replace the character at that index with any lowercase English letter.

Return true if it is possible to make s a subsequence of t; otherwise, return false.

 
Example 1:


Input: s = &quot;cat&quot;, t = &quot;chat&quot;

Output: true

Explanation:


	Replace s[1] from &#39;a&#39; to &#39;h&#39;. The resulting string is &quot;cht&quot;.
	&quot;cht&quot; is a subsequence of &quot;chat&quot; because we can match &#39;c&#39;, &#39;h&#39;, and &#39;t&#39; in order.



Example 2:


Input: s = &quot;plane&quot;, t = &quot;apple&quot;

Output: false

Explanation:


	The characters &#39;p&#39;, &#39;l&#39;, and &#39;e&#39; can be matched in t, but the remaining characters cannot be matched while preserving the required order.
	Even after replacing any one character in s, it is impossible to make s a subsequence of t.



 
Constraints:


	1 <= s.length, t.length <= 105
	s and t consist only of lowercase English letters.

---

### 💡 Solution (Language)

```cpp
// Paste your solution here


---

## AI Generated Solution

To solve the LeetCode problem "Subsequence After One Replacement", we need to determine if we can obtain a valid subsequence by making at most one replacement in the input string `s`. Let's analyze the problem and provide a C++ solution.

### Problem Understanding

We are given a string `s`, and we can replace any character in `s` with another character. We need to check if there exists a subsequence (which is obtained by deleting some characters without changing the order) of this modified string that is equal to the target string `t`.

### Steps to Solve

1. **Two Pointers Technique**: We will use a two-pointer technique to traverse the strings `s` and `t`. The idea is to maintain our current index for both strings and check if the characters match.

2. **Replacement Logic**: We will check at each character in `s` if we can match it with the corresponding character in `t`. If they do not match:
   - We can simulate a replacement and see if the rest of the characters can still form a valid subsequence.

3. **Avoid Excess Character Consumption**: Pay attention to where we are in the string `t` because once we decide to skip a character in `s` or replace it, we need to ensure that the remaining characters can still give us enough characters to match the remaining characters in `t`.

### C++ Implementation

Here's a possible implementation based on the above logic:

```cpp
#include <iostream>
#include <string>

class Solution {
public:
    bool canFormSubsequenceWithOneReplacement(std::string s, std::string t) {
        int n = s.size();
        int m = t.size();
        int j = 0;

        // Traverse each character in s
        for (int i = 0; i < n; ++i) {
            // If characters match, advance pointer in t
            if (j < m && s[i] == t[j]) {
                j++;
            }
            // If characters do not match, simulate replacement
            else if (j < m && s[i] != t[j]) {
                // Check if we can skip this character (i.e., pretend we replace it)
                if (j + 1 < m && s[i] == t[j + 1]) {
                    // Advance pointer in t but not in s
                    j++;
                }
                // If we made a replacement, stop further checking
                else {
                    // Only one replacement allowed
                    if (j >= m) return false; // can't match t anymore
                    // Otherwise, continue on without advancing in s
                }
            }
        }

        // If we've matched all characters in t
        return j == m;
    }
};

int main() {
    Solution solution;
    std::string s = "abcde";
    std::string t = "ace";
    bool result = solution.canFormSubsequenceWithOneReplacement(s, t);
    std::cout << (result ? "true" : "false") << std::endl;
    return 0;
}
```

### Explanation of the Implementation

1. **Initialization**: We start with pointer `j` at the beginning of the string `t`.

2. **Main Loop**: We loop through each character in `s`:
   - If characters match, both pointers increment.
   - If they don't match:
     - We check if we can match the next character in `t` with the current character in `s`, simulating a replacement.

3. **Final Check**: At the end of the traversal, if `j` has reached the length of `t`, it means we've successfully matched all characters in `t` as a subsequence of `s` (considering one possible replacement). Otherwise, we return false.

4. **Output**: The function returns a boolean indicating whether we can form the subsequence or not, which gets printed in the `main` function.

### Complexity Analysis
- **Time Complexity**: O(n), where n is the length of `s`, because we are essentially making a single pass through `s`.
- **Space Complexity**: O(1) since we are using only a constant amount of additional space.

This solution is efficient and meets the problem requirements.