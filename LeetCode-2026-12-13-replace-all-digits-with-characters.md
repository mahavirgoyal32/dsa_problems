# LeetCode Daily – 2026-12-13

## 🧠 Problem #1844 – **Replace All Digits with Characters**
**Difficulty:** Easy  
**Link:** [LeetCode Problem](https://leetcode.com/problems/replace-all-digits-with-characters)

---

### 📝 Problem Description

You are given a 0-indexed string s that has lowercase English letters in its even indices and digits in its odd indices.

You must perform an operation shift(c, x), where c is a character and x is a digit, that returns the xth character after c.


	For example, shift(&#39;a&#39;, 5) = &#39;f&#39; and shift(&#39;x&#39;, 0) = &#39;x&#39;.


For every odd index i, you want to replace the digit s[i] with the result of the shift(s[i-1], s[i]) operation.

Return s after replacing all digits. It is guaranteed that shift(s[i-1], s[i]) will never exceed &#39;z&#39;.

Note that shift(c, x) is not a preloaded function, but an operation to be implemented as part of the solution.

 
Example 1:


Input: s = &quot;a1c1e1&quot;
Output: &quot;abcdef&quot;
Explanation: The digits are replaced as follows:
- s[1] -> shift(&#39;a&#39;,1) = &#39;b&#39;
- s[3] -> shift(&#39;c&#39;,1) = &#39;d&#39;
- s[5] -> shift(&#39;e&#39;,1) = &#39;f&#39;

Example 2:


Input: s = &quot;a1b2c3d4e&quot;
Output: &quot;abbdcfdhe&quot;
Explanation: The digits are replaced as follows:
- s[1] -> shift(&#39;a&#39;,1) = &#39;b&#39;
- s[3] -> shift(&#39;b&#39;,2) = &#39;d&#39;
- s[5] -> shift(&#39;c&#39;,3) = &#39;f&#39;
- s[7] -> shift(&#39;d&#39;,4) = &#39;h&#39;

 
Constraints:


	1 <= s.length <= 100
	s consists only of lowercase English letters and digits.
	shift(s[i-1], s[i]) <= &#39;z&#39; for all odd indices i.

---

### 💡 Solution (Language)

```cpp
// Paste your solution here


---

## AI Generated Solution

Sure! Let's solve the LeetCode problem "Replace All Digits with Characters".

### Problem Statement:
You are given a string `s` that consists of lowercase English letters and digits. You need to replace every digit `d` in the string with the character that is `d` positions away from the character before it (if it exists). If there is no character before the digit (i.e., if the digit is at the start of the string), it remains unchanged.

### Example:
If the input string is `"a1c1e1"`, the output should be `"abde"` because:
- 'a' + 1 = 'b'
- 'c' + 1 = 'd'
- 'e' + 1 = 'f'

### Approach:
1. Initialize an empty result string called `result`.
2. Iterate through each character in the string `s`.
3. If the character is a letter, add it to the `result`.
4. If the character is a digit:
   - Find the previous character that was added to `result`.
   - Replace the digit with the character that is `d` positions after the previous character.
5. Return the resulting string.

### Complexity:
- Time Complexity: O(n), where n is the length of the string, as we traverse the string once.
- Space Complexity: O(n) in the worst case for the result string.

### Implementation in C++:
Here’s the C++ code to solve the problem:

```cpp
#include <iostream>
#include <string>

std::string replaceDigits(std::string s) {
    std::string result;
    
    // Loop through each character in the string
    for (size_t i = 0; i < s.size(); ++i) {
        char current = s[i];
        
        // If the character is a letter, append to result
        if (isalpha(current)) {
            result.push_back(current);
        }
        // If the character is a digit
        else if (isdigit(current)) {
            // Previous character in result must exist
            if (!result.empty()) {
                // Get the integer value of the digit
                int digit = current - '0';
                // Get the last character in the result
                char lastChar = result.back();
                // Calculate the new character
                char newChar = lastChar + digit;
                result.push_back(newChar);
            }
        }
    }
    
    return result;
}

int main() {
    std::string input = "a1c1e1";
    std::string output = replaceDigits(input);
    std::cout << "Output: " << output << std::endl; // Output: "abcdef"
    return 0;
}
```

### Explanation of the Code:
1. We define a function `replaceDigits` that takes a string `s` as input and initializes an empty string `result`.
2. The loop iterates through each character in the string `s`. 
3. If a character is alphabetical (checked using `isalpha`), it is directly appended to `result`.
4. If a character is a digit (checked using `isdigit`), we ensure that there is a previous character in `result`. We then calculate the new character using the previous character and the digit.
5. Finally, the resulting string is returned, and we print it in the `main` function.

This implementation correctly achieves the goal of replacing all digits with the corresponding characters based on their position in the string.