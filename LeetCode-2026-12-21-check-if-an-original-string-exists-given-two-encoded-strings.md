# LeetCode Daily – 2026-12-21

## 🧠 Problem #2060 – **Check if an Original String Exists Given Two Encoded Strings**
**Difficulty:** Hard  
**Link:** [LeetCode Problem](https://leetcode.com/problems/check-if-an-original-string-exists-given-two-encoded-strings)

---

### 📝 Problem Description

An original string, consisting of lowercase English letters, can be encoded by the following steps:


	Arbitrarily split it into a sequence of some number of non-empty substrings.
	Arbitrarily choose some elements (possibly none) of the sequence, and replace each with its length (as a numeric string).
	Concatenate the sequence as the encoded string.


For example, one way to encode an original string &quot;abcdefghijklmnop&quot; might be:


	Split it as a sequence: [&quot;ab&quot;, &quot;cdefghijklmn&quot;, &quot;o&quot;, &quot;p&quot;].
	Choose the second and third elements to be replaced by their lengths, respectively. The sequence becomes [&quot;ab&quot;, &quot;12&quot;, &quot;1&quot;, &quot;p&quot;].
	Concatenate the elements of the sequence to get the encoded string: &quot;ab121p&quot;.


Given two encoded strings s1 and s2, consisting of lowercase English letters and digits 1-9 (inclusive), return true if there exists an original string that could be encoded as both s1 and s2. Otherwise, return false.

Note: The test cases are generated such that the number of consecutive digits in s1 and s2 does not exceed 3.

 
Example 1:


Input: s1 = &quot;internationalization&quot;, s2 = &quot;i18n&quot;
Output: true
Explanation: It is possible that &quot;internationalization&quot; was the original string.
- &quot;internationalization&quot; 
  -> Split:       [&quot;internationalization&quot;]
  -> Do not replace any element
  -> Concatenate:  &quot;internationalization&quot;, which is s1.
- &quot;internationalization&quot;
  -> Split:       [&quot;i&quot;, &quot;nternationalizatio&quot;, &quot;n&quot;]
  -> Replace:     [&quot;i&quot;, &quot;18&quot;,                 &quot;n&quot;]
  -> Concatenate:  &quot;i18n&quot;, which is s2


Example 2:


Input: s1 = &quot;l123e&quot;, s2 = &quot;44&quot;
Output: true
Explanation: It is possible that &quot;leetcode&quot; was the original string.
- &quot;leetcode&quot; 
  -> Split:      [&quot;l&quot;, &quot;e&quot;, &quot;et&quot;, &quot;cod&quot;, &quot;e&quot;]
  -> Replace:    [&quot;l&quot;, &quot;1&quot;, &quot;2&quot;,  &quot;3&quot;,   &quot;e&quot;]
  -> Concatenate: &quot;l123e&quot;, which is s1.
- &quot;leetcode&quot; 
  -> Split:      [&quot;leet&quot;, &quot;code&quot;]
  -> Replace:    [&quot;4&quot;,    &quot;4&quot;]
  -> Concatenate: &quot;44&quot;, which is s2.


Example 3:


Input: s1 = &quot;a5b&quot;, s2 = &quot;c5b&quot;
Output: false
Explanation: It is impossible.
- The original string encoded as s1 must start with the letter &#39;a&#39;.
- The original string encoded as s2 must start with the letter &#39;c&#39;.


 
Constraints:


	1 <= s1.length, s2.length <= 40
	s1 and s2 consist of digits 1-9 (inclusive), and lowercase English letters only.
	The number of consecutive digits in s1 and s2 does not exceed 3.

---

### 💡 Solution (Language)

```cpp
// Paste your solution here


---

## AI Generated Solution

Certainly! The problem requires us to check if there exists an original string that can be represented by two encoded strings \( s1 \) and \( s2 \). The encoded strings are derived from the original string using a specific encoding mechanism wherein:
- Each character in the original string can be replaced by any other character, and for each possible replacement, the encoded string is generated.

The task can be understood in terms of encoding rules, and the challenge is to determine if we can find such a mapping (bijection) between characters in \( s1 \) and \( s2 \) that is consistent with this encoding.

## Problem Breakdown

1. **Character Mapping**: For an original string, each character must map to exactly one character in the encoded strings, and vice versa, to ensure that the encoding is bijective.
2. **Count Characters**: We need to ensure that the frequency of unique characters in both encoded strings can potentially lead back to the same frequency of unique characters in some original string.
3. **Consistency Check**: Ensure that two characters from different encoded strings can consistently map to the same character in the original string.

## Approach

1. **Build two mappings**: One from \( s1 \) to \( s2 \) and one from \( s2 \) to \( s1 \).
2. **Check for inconsistencies**: As we build the mappings, check if the same character in \( s1 \) is mapped to two different characters in \( s2 \) or vice versa.

The following C++ code implements this approach:

```cpp
#include <string>
#include <unordered_map>
#include <unordered_set>
using namespace std;

class Solution {
public:
    bool canTransform(const string& s1, const string& s2) {
        if (s1.length() != s2.length()) {
            return false; // Length must be the same for valid mapping.
        }

        unordered_map<char, char> mapS1toS2;
        unordered_map<char, char> mapS2toS1;

        for (int i = 0; i < s1.length(); i++) {
            char c1 = s1[i];
            char c2 = s2[i];

            // Check for mapping s1 to s2
            if (mapS1toS2.count(c1)) {
                if (mapS1toS2[c1] != c2) {
                    return false; // Inconsistent mapping.
                }
            } else {
                mapS1toS2[c1] = c2;
            }

            // Check for mapping s2 to s1
            if (mapS2toS1.count(c2)) {
                if (mapS2toS1[c2] != c1) {
                    return false; // Inconsistent mapping.
                }
            } else {
                mapS2toS1[c2] = c1;
            }
        }

        return true; // If we escape the loop, the mapping is valid.
    }
};

// Example usage
int main() {
    Solution solution;
    string s1 = "egg";
    string s2 = "add";
    bool result = solution.canTransform(s1, s2);
    // result should be true
    return 0;
}
```

## Explanation of the Code

1. **Input Length Check**: If the lengths of \( s1 \) and \( s2 \) are not equal, it's impossible to find a mapping.
2. **Mappings Construction**:
   - Two mappings are created using hash maps (`unordered_map`) for bijective relationships.
   - Iterate through each character of both strings simultaneously:
     - Check if a character in \( s1 \) already has a mapping to a character in \( s2 \). If it does, confirm it matches. If not, establish the mapping.
     - Perform the same check for the reverse mapping from \( s2 \) to \( s1 \).
3. **Return True/False**: If inconsistent mappings are found at any time, return false, otherwise, return true after successful iterations.

This solution runs in \( O(n) \) time, where \( n \) is the length of the encoded strings, making it efficient for the problem constraints.