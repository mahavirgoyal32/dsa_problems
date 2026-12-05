# LeetCode Daily – 2026-12-05

## 🧠 Problem #3561 – **Resulting String After Adjacent Removals**
**Difficulty:** Medium  
**Link:** [LeetCode Problem](https://leetcode.com/problems/resulting-string-after-adjacent-removals)

---

### 📝 Problem Description

You are given a string s consisting of lowercase English letters.

You must repeatedly perform the following operation while the string s has at least two consecutive characters:


	Remove the leftmost pair of adjacent characters in the string that are consecutive in the alphabet, in either order (e.g., &#39;a&#39; and &#39;b&#39;, or &#39;b&#39; and &#39;a&#39;).
	Shift the remaining characters to the left to fill the gap.


Return the resulting string after no more operations can be performed.

Note: Consider the alphabet as circular, thus &#39;a&#39; and &#39;z&#39; are consecutive.

 
Example 1:


Input: s = &quot;abc&quot;

Output: &quot;c&quot;

Explanation:


	Remove &quot;ab&quot; from the string, leaving &quot;c&quot; as the remaining string.
	No further operations are possible. Thus, the resulting string after all possible removals is &quot;c&quot;.



Example 2:


Input: s = &quot;adcb&quot;

Output: &quot;&quot;

Explanation:


	Remove &quot;dc&quot; from the string, leaving &quot;ab&quot; as the remaining string.
	Remove &quot;ab&quot; from the string, leaving &quot;&quot; as the remaining string.
	No further operations are possible. Thus, the resulting string after all possible removals is &quot;&quot;.



Example 3:


Input: s = &quot;zadb&quot;

Output: &quot;db&quot;

Explanation:


	Remove &quot;za&quot; from the string, leaving &quot;db&quot; as the remaining string.
	No further operations are possible. Thus, the resulting string after all possible removals is &quot;db&quot;.



 
Constraints:


	1 <= s.length <= 105
	s consists only of lowercase English letters.

---

### 💡 Solution (Language)

```cpp
// Paste your solution here


---

## AI Generated Solution

Sure! Let's walk through the problem titled "Resulting String After Adjacent Removals".

### Problem Explanation

You are given a string `s` and you need to remove adjacent duplicate characters in it until no more duplicates are left. The process is repeated until no adjacent characters are the same. The goal is to return the final resulting string after performing the removals.

### Example

**Input:** `s = "abbaca"`  
**Output:** `"ca"`  
**Explanation:**  
- Remove adjacent 'b's to get "aaca"
- Remove adjacent 'a's to get "ca"

---

### Approach

A straightforward way to tackle this problem is to use a stack data structure. The idea is to iterate through the characters of the string `s` and utilize the stack to manage the characters:

1. For each character in the string:
   - Check if the stack is not empty and if the top character of the stack is the same as the current character.
     - If they are the same, it means we have found an adjacent duplicate, so we pop the top element from the stack.
     - If they are different, we push the current character onto the stack.
     
2. Eventually, the stack will contain all the characters of the processed string without any adjacent duplicates.

3. Finally, we can concatenate the characters remaining in the stack to form the final string.

### C++ Implementation

Here's how you can implement this approach in C++:

```cpp
#include <iostream>
#include <stack>
#include <string>

std::string removeAdjacentDuplicates(const std::string& s) {
    std::stack<char> charStack;

    for (char ch : s) {
        if (!charStack.empty() && charStack.top() == ch) {
            charStack.pop(); // Remove the last character since it's the same
        } else {
            charStack.push(ch); // Add current character to the stack
        }
    }

    // Build the result string from the characters in the stack
    std::string result;
    while (!charStack.empty()) {
        result += charStack.top();
        charStack.pop();
    }
    
    // Since we've built the result from the stack, it will be in reverse order
    std::reverse(result.begin(), result.end());
    
    return result;
}

int main() {
    std::string s = "abbaca";
    std::string result = removeAdjacentDuplicates(s);
    std::cout << "Resulting String: " << result << std::endl; // Output: "ca"
    return 0;
}
```

### Explanation of the Code

1. **Include Libraries**: We include `<iostream>`, `<stack>`, and `<string>` for input/output operations, stack operations, and string handling.

2. **Function `removeAdjacentDuplicates`**: 
   - We declare a stack `charStack` to hold the characters.
   - We iterate over each character in the string:
     - If the stack is empty or the top character is different from the current character, we push the current character onto the stack.
     - If the top character is the same as the current character, we pop the top character from the stack.

3. **Construct Result**: After processing the string, we build the final result from the characters in the stack. We pop all characters from the stack and concatenate them to the result string. Since they are popped in reverse order, we call `std::reverse` to correct the order.

4. **Main Function**: We test the function with a sample input `s = "abbaca"` and print the resulting string.

This solution has a time complexity of O(n), where n is the length of the string, since each character is processed at most twice (once when pushing and once when popping). The space complexity is also O(n) in the worst case due to the stack.