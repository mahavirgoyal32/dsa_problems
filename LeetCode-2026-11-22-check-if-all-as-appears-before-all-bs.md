# LeetCode Daily – 2026-11-22

## 🧠 Problem #2124 – **Check if All A's Appears Before All B's**
**Difficulty:** Easy  
**Link:** [LeetCode Problem](https://leetcode.com/problems/check-if-all-as-appears-before-all-bs)

---

### 📝 Problem Description

Given a string s consisting of only the characters &#39;a&#39; and &#39;b&#39;, return true if every &#39;a&#39; appears before every &#39;b&#39; in the string. Otherwise, return false.

 
Example 1:


Input: s = &quot;aaabbb&quot;
Output: true
Explanation:
The &#39;a&#39;s are at indices 0, 1, and 2, while the &#39;b&#39;s are at indices 3, 4, and 5.
Hence, every &#39;a&#39; appears before every &#39;b&#39; and we return true.


Example 2:


Input: s = &quot;abab&quot;
Output: false
Explanation:
There is an &#39;a&#39; at index 2 and a &#39;b&#39; at index 1.
Hence, not every &#39;a&#39; appears before every &#39;b&#39; and we return false.


Example 3:


Input: s = &quot;bbb&quot;
Output: true
Explanation:
There are no &#39;a&#39;s, hence, every &#39;a&#39; appears before every &#39;b&#39; and we return true.


 
Constraints:


	1 <= s.length <= 100
	s[i] is either &#39;a&#39; or &#39;b&#39;.

---

### 💡 Solution (Language)

```cpp
// Paste your solution here


---

## AI Generated Solution

To solve the LeetCode problem "Check if All A's Appears Before All B's", we need to determine if all occurrences of the character 'A' in a given string appear before any occurrence of the character 'B'. If we find any 'B' before encountering all 'A's, the conditions of the problem are violated.

### Approach:

1. **Iterate through the string character by character**:
   - As we encounter 'A's, we simply continue.
   - If we encounter a 'B':
     - We should ensure that we do not find any 'A' afterwards in the string.
   
2. **Track if we have encountered a 'B'**:
   - Once we see the first 'B', we need to ensure that we do not encounter any 'A'.

3. **Return the result**:
   - If we complete the iteration without finding 'A' after encountering 'B', we return true. Otherwise, we return false.

### C++ Code Implementation:

```cpp
#include <iostream>
#include <string>

class Solution {
public:
    bool checkString(std::string s) {
        bool seenB = false; // This flag indicates if we have encountered 'B'
        
        for (char c : s) {
            if (c == 'A') {
                // If we have seen 'B' before, it is invalid
                if (seenB) {
                    return false;
                }
            } else if (c == 'B') {
                // Set seenB to true if we encounter 'B'
                seenB = true;
            }
        }
        
        return true; // If we pass through the string without issues
    }
};

// Example usage
int main() {
    Solution solution;
    std::string test1 = "aaabbb";
    std::string test2 = "abab";
    
    std::cout << std::boolalpha; // This will print bool values as true/false
    std::cout << "Test 1 (aaabbb): " << solution.checkString(test1) << std::endl; // Expected: true
    std::cout << "Test 2 (abab): " << solution.checkString(test2) << std::endl; // Expected: false
    
    return 0;
}
```

### Explanation of the Code:

1. **Class and Method Definition**:
   - We define a class `Solution` with a public method `checkString` which takes a string as input and returns a boolean.

2. **Flag Initialization**:
   - We utilize a boolean variable `seenB` to track if we have encountered any 'B'. Initially, it is set to `false`.

3. **Iterating through the string**:
   - We loop through each character in the input string `s`.
   - If we encounter an 'A' and `seenB` is `true`, we immediately return `false` since it means an 'A' appeared after a 'B'.
   - If we find 'B', we set `seenB` to `true`, indicating that we are now in the 'B' phase of the string.

4. **Return Final Result**:
   - If we finish the loop without returning `false`, we return `true`, indicating that all 'A's appeared before all 'B's.

### Conclusion

This solution is efficient, operating in O(n) time complexity, where n is the length of the string, since we only traverse the string once. It also uses O(1) space since we are using only a few variables regardless of the input size.