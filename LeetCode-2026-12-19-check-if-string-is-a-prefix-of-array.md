# LeetCode Daily – 2026-12-19

## 🧠 Problem #1961 – **Check If String Is a Prefix of Array**
**Difficulty:** Easy  
**Link:** [LeetCode Problem](https://leetcode.com/problems/check-if-string-is-a-prefix-of-array)

---

### 📝 Problem Description

Given a string s and an array of strings words, determine whether s is a prefix string of words.

A string s is a prefix string of words if s can be made by concatenating the first k strings in words for some positive k no larger than words.length.

Return true if s is a prefix string of words, or false otherwise.

 
Example 1:


Input: s = &quot;iloveleetcode&quot;, words = [&quot;i&quot;,&quot;love&quot;,&quot;leetcode&quot;,&quot;apples&quot;]
Output: true
Explanation:
s can be made by concatenating &quot;i&quot;, &quot;love&quot;, and &quot;leetcode&quot; together.


Example 2:


Input: s = &quot;iloveleetcode&quot;, words = [&quot;apples&quot;,&quot;i&quot;,&quot;love&quot;,&quot;leetcode&quot;]
Output: false
Explanation:
It is impossible to make s using a prefix of arr.

 
Constraints:


	1 <= words.length <= 100
	1 <= words[i].length <= 20
	1 <= s.length <= 1000
	words[i] and s consist of only lowercase English letters.

---

### 💡 Solution (Language)

```cpp
// Paste your solution here


---

## AI Generated Solution

Certainly! Let's delve into the problem titled "Check If String Is a Prefix of Array". The task is to determine if a given string is a prefix of the concatenated strings formed by an array of strings.

### Problem Explanation

You are given:
1. An array of strings `words`.
2. A single string `s`.

Your goal is to check if `s` can be formed by concatenating the strings in `words` in order, starting from the first string. The concatenation of `words` means that we combine the strings one after another.

### Steps to Solve the Problem

1. **Concatenation**: Start with an empty string and keep appending strings from the `words` array until the combined string either:
   - Matches `s`
   - Is longer than `s` (in which case `s` cannot be a prefix).

2. **Prefix Check**: After building the concatenated string, check if `s` equals the beginning part of this string.

3. **Efficiency**: This approach directly checks the concatenated string's length against `s` to avoid unnecessary checks and stops early.

### C++ Implementation

Here’s a straightforward C++ implementation that follows the above logic:

```cpp
#include <vector>
#include <string>

class Solution {
public:
    bool isPrefixString(std::string s, std::vector<std::string>& words) {
        std::string concatenated = "";
        
        for (const std::string& word : words) {
            concatenated += word; // Concatenate the current word
            
            // Check if the concatenated string is already longer than `s`
            if (concatenated.length() > s.length()) {
                return false; // `s` cannot be a prefix if concatenated is longer
            }
            
            // Check if the concatenated string matches `s`
            if (concatenated == s) {
                return true; // Found the exact match as prefix
            }
        }
        
        return false; // If we've completed the loop without a match
    }
};
```

### Explanation of the Code:

1. **Initialization**: We create an empty string `concatenated` to build our result.

2. **Loop through `words`**: We iterate over each string `word` in the `words` array and append it to `concatenated`.

3. **Length Check**: 
   - If at any point the length of `concatenated` exceeds the length of `s`, we return `false` since `s` cannot be a prefix of a longer string.

4. **Exact Match**: After appending a word, we check if `concatenated` equals `s`. If it does, we return `true`.

5. **Completion Check**: After completing the loop, if we’ve not returned `true`, it means `s` isn’t a prefix of the concatenated strings, so we return `false`.

### Time Complexity

The time complexity of this solution is \(O(n)\), where \(n\) is the total number of characters in all strings in `words`, because we concatenate each string once.

### Space Complexity

The space complexity is \(O(m)\), where \(m\) is the length of the string `s`, since we construct the concatenated string.

This solution should efficiently check if `s` is a prefix of the concatenated strings in `words`.