# LeetCode Daily – 2026-12-09

## 🧠 Problem #2301 – **Match Substring After Replacement**
**Difficulty:** Hard  
**Link:** [LeetCode Problem](https://leetcode.com/problems/match-substring-after-replacement)

---

### 📝 Problem Description

You are given two strings s and sub. You are also given a 2D character array mappings where mappings[i] = [oldi, newi] indicates that you may perform the following operation any number of times:


	Replace a character oldi of sub with newi.


Each character in sub cannot be replaced more than once.

Return true if it is possible to make sub a substring of s by replacing zero or more characters according to mappings. Otherwise, return false.

A substring is a contiguous non-empty sequence of characters within a string.

 
Example 1:


Input: s = &quot;fool3e7bar&quot;, sub = &quot;leet&quot;, mappings = [[&quot;e&quot;,&quot;3&quot;],[&quot;t&quot;,&quot;7&quot;],[&quot;t&quot;,&quot;8&quot;]]
Output: true
Explanation: Replace the first &#39;e&#39; in sub with &#39;3&#39; and &#39;t&#39; in sub with &#39;7&#39;.
Now sub = &quot;l3e7&quot; is a substring of s, so we return true.

Example 2:


Input: s = &quot;fooleetbar&quot;, sub = &quot;f00l&quot;, mappings = [[&quot;o&quot;,&quot;0&quot;]]
Output: false
Explanation: The string &quot;f00l&quot; is not a substring of s and no replacements can be made.
Note that we cannot replace &#39;0&#39; with &#39;o&#39;.


Example 3:


Input: s = &quot;Fool33tbaR&quot;, sub = &quot;leetd&quot;, mappings = [[&quot;e&quot;,&quot;3&quot;],[&quot;t&quot;,&quot;7&quot;],[&quot;t&quot;,&quot;8&quot;],[&quot;d&quot;,&quot;b&quot;],[&quot;p&quot;,&quot;b&quot;]]
Output: true
Explanation: Replace the first and second &#39;e&#39; in sub with &#39;3&#39; and &#39;d&#39; in sub with &#39;b&#39;.
Now sub = &quot;l33tb&quot; is a substring of s, so we return true.



 
Constraints:


	1 <= sub.length <= s.length <= 5000
	0 <= mappings.length <= 1000
	mappings[i].length == 2
	oldi != newi
	s and sub consist of uppercase and lowercase English letters and digits.
	oldi and newi are either uppercase or lowercase English letters or digits.

---

### 💡 Solution (Language)

```cpp
// Paste your solution here


---

## AI Generated Solution

To solve the problem "Match Substring After Replacement", we'll go through the problem statement and then step-by-step implement a solution in C++. The problem requires us to determine if we can transform a given string `s1` into another string `s2` by replacing the characters in `s1` with certain characters from a replacement string.

### Problem Breakdown
- You're given two strings `s1` and `s2` of the same length and a string of characters called `subs`, which can replace any character in `s1`.
- You need to check if it's possible to get `s2` from `s1` by replacing characters in `s1` with characters from `subs`.

### Key Points to Consider
1. **Character Mapping**: Each character in `s1` can only be replaced with characters in `subs`.
2. **Replacement Rules**: A character in `s1` must either match the corresponding character in `s2` or be able to be replaced by a character from `subs`.
3. **Character Frequency**: We need to ensure that any character in `s2` not present in `s1` may need to be replaceable from `subs`.

### Solution Approach
1. Create a count of each character from the `subs` string.
2. Iterate through both `s1` and `s2`, and for each character:
   - If they are the same, continue.
   - If they are different, check if the character in `s2` is available in `subs`.
3. If we can satisfy these conditions for all characters, we return true; otherwise, false.

### C++ Implementation

Here’s a sample C++ code that implements the above logic:

```cpp
#include <unordered_map>
#include <string>
#include <iostream>

bool canTransform(std::string s1, std::string s2, std::string subs) {
    // Create a frequency map from the replacement characters
    std::unordered_map<char, int> subsCount;
    for (char ch : subs) {
        subsCount[ch]++;
    }

    for (size_t i = 0; i < s1.length(); ++i) {
        if (s1[i] == s2[i]) {
            continue;  // If characters are the same, move to the next
        } 
        // If they are different, check for replacement character
        if (subsCount[s2[i]] > 0) {
            // Use one occurrence of the substitution character
            subsCount[s2[i]]--;
        } else {
            // Cannot replace, return false
            return false;
        }
    }
    
    return true;  // All characters can be transformed
}

int main() {
    std::string s1 = "abcd";
    std::string s2 = "abxd";
    std::string subs = "x";
    bool result = canTransform(s1, s2, subs);
    std::cout << (result ? "True" : "False") << std::endl;  // Output: True
    return 0;
}
```

### Explanation of the Code
1. **Frequency Map Creation**: We use an unordered map to count how many times each character in `subs` occurs.
2. **Character Comparison Logic**: We traverse through each character of `s1` and `s2`:
   - If both characters match, we continue to the next character.
   - If they do not match, we check if the required character in `s2` can be replaced using the available characters in the `subs`.
   - If any character in `s2` cannot be replaced, we return false immediately.
3. **Successful Transformation Check**: If we go through the entire string without returning false, it means all necessary transformations are possible.

This algorithm runs in linear time complexity O(n) where n is the length of the strings, which is efficient for this problem.