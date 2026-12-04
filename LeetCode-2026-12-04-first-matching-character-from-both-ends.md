# LeetCode Daily – 2026-12-04

## 🧠 Problem #3884 – **First Matching Character From Both Ends**
**Difficulty:** Easy  
**Link:** [LeetCode Problem](https://leetcode.com/problems/first-matching-character-from-both-ends)

---

### 📝 Problem Description

You are given a string s of length n consisting of lowercase English letters.

Return the smallest index i such that s[i] == s[n - i - 1].

If no such index exists, return -1.

 
Example 1:


Input: s = &quot;abcacbd&quot;

Output: 1

Explanation:

At index i = 1, s[1] and s[5] are both &#39;b&#39;.

No smaller index satisfies the condition, so the answer is 1.


Example 2:


Input: s = &quot;abc&quot;

Output: 1

Explanation:

​​​​​​​At index i = 1, the two compared positions coincide, so both characters are &#39;b&#39;.

No smaller index satisfies the condition, so the answer is 1.


Example 3:


Input: s = &quot;abcdab&quot;

Output: -1

Explanation:

​​​​​​​For every index i, the characters at positions i and n - i - 1 are different.

Therefore, no valid index exists, so the answer is -1.


 
Constraints:


	1 <= n == s.length <= 100
	s consists of lowercase English letters.

---

### 💡 Solution (Language)

```cpp
// Paste your solution here


---

## AI Generated Solution

Sure! Let's solve the LeetCode problem titled "First Matching Character From Both Ends."

## Problem Statement

You are given a string `s`. You need to find the first character which matches from both ends of the string. If there is a match, return the character; otherwise, return an empty string.

Here's a more detailed breakdown of the problem:
- Iterate from the beginning of the string toward the end and from the end of the string toward the beginning.
- Compare the characters at these positions.
- The first matching character from both ends is our answer.

## Example

Input:
```
s = "abca"
```
Output:
```
"a"
```

Input:
```
s = "abc"
```
Output:
```
""
```

## C++ Implementation

Here’s how you can implement the solution in C++:

```cpp
#include <iostream>
#include <string>

std::string firstMatchingCharacterFromEnds(const std::string& s) {
    int n = s.length();
    
    for (int i = 0; i < n / 2; ++i) {
        if (s[i] == s[n - 1 - i]) {
            return std::string(1, s[i]); // Return the matching character
        }
    }
    
    return ""; // Return empty string if no match is found
}

int main() {
    std::string s1 = "abca";
    std::string s2 = "abc";

    std::cout << "First matching character from ends (s1): " 
              << firstMatchingCharacterFromEnds(s1) << std::endl;
    std::cout << "First matching character from ends (s2): " 
              << firstMatchingCharacterFromEnds(s2) << std::endl;

    return 0;
}
```

### Explanation of the Code:

1. **Function Definition**:
   - We define a function `firstMatchingCharacterFromEnds` that takes a `const std::string& s` as its input.
  
2. **Length Calculation**:
   - We calculate `n`, the length of the string `s`, to determine how many iterations we need to perform.

3. **Iterating through the String**:
   - We loop from `0` to `n / 2`. The loop checks characters at positions `i` (from the start) and `n - 1 - i` (from the end).
   - During each iteration, we check if the characters at these positions are equal.

4. **Returning the Result**:
   - If we find a match, we create a new string with the matching character and return it.
   - If no match is found after the loop completes, we return an empty string.

5. **Testing the Function**:
   - In the `main` function, we test our function with two examples, printing the results to verify correctness.

### Complexity Analysis:
- **Time Complexity**: O(n), where n is the length of the string. In the worst case, we might have to check up to n/2 characters.
- **Space Complexity**: O(1), as we are using only a constant amount of extra space.

This implementation should solve the problem efficiently and correctly!