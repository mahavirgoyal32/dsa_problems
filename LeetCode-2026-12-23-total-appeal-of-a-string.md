# LeetCode Daily – 2026-12-23

## 🧠 Problem #2262 – **Total Appeal of A String**
**Difficulty:** Hard  
**Link:** [LeetCode Problem](https://leetcode.com/problems/total-appeal-of-a-string)

---

### 📝 Problem Description

The appeal of a string is the number of distinct characters found in the string.


	For example, the appeal of &quot;abbca&quot; is 3 because it has 3 distinct characters: &#39;a&#39;, &#39;b&#39;, and &#39;c&#39;.


Given a string s, return the total appeal of all of its substrings.

A substring is a contiguous sequence of characters within a string.

 
Example 1:


Input: s = &quot;abbca&quot;
Output: 28
Explanation: The following are the substrings of &quot;abbca&quot;:
- Substrings of length 1: &quot;a&quot;, &quot;b&quot;, &quot;b&quot;, &quot;c&quot;, &quot;a&quot; have an appeal of 1, 1, 1, 1, and 1 respectively. The sum is 5.
- Substrings of length 2: &quot;ab&quot;, &quot;bb&quot;, &quot;bc&quot;, &quot;ca&quot; have an appeal of 2, 1, 2, and 2 respectively. The sum is 7.
- Substrings of length 3: &quot;abb&quot;, &quot;bbc&quot;, &quot;bca&quot; have an appeal of 2, 2, and 3 respectively. The sum is 7.
- Substrings of length 4: &quot;abbc&quot;, &quot;bbca&quot; have an appeal of 3 and 3 respectively. The sum is 6.
- Substrings of length 5: &quot;abbca&quot; has an appeal of 3. The sum is 3.
The total sum is 5 + 7 + 7 + 6 + 3 = 28.


Example 2:


Input: s = &quot;code&quot;
Output: 20
Explanation: The following are the substrings of &quot;code&quot;:
- Substrings of length 1: &quot;c&quot;, &quot;o&quot;, &quot;d&quot;, &quot;e&quot; have an appeal of 1, 1, 1, and 1 respectively. The sum is 4.
- Substrings of length 2: &quot;co&quot;, &quot;od&quot;, &quot;de&quot; have an appeal of 2, 2, and 2 respectively. The sum is 6.
- Substrings of length 3: &quot;cod&quot;, &quot;ode&quot; have an appeal of 3 and 3 respectively. The sum is 6.
- Substrings of length 4: &quot;code&quot; has an appeal of 4. The sum is 4.
The total sum is 4 + 6 + 6 + 4 = 20.


 
Constraints:


	1 <= s.length <= 105
	s consists of lowercase English letters.

---

### 💡 Solution (Language)

```cpp
// Paste your solution here


---

## AI Generated Solution

Sure! The LeetCode problem "Total Appeal of A String" requires calculating the appeal of a string, where the appeal is defined as the total number of distinct substrings that can be formed using characters from the string. In this case, we interpret the appeal related to the indices of characters and their contributions to substrings. 

### Problem Explanation:

For each character in the string, we need to find how many substrings it contributes to. The contribution is determined by the distance from the nearest previous occurrence of the character to the nearest next occurrence. 

**Formally:**
- Consider character `s[i]`. 
- Let `last[j]` be the last index where `s[j] == s[i]` before `i`.
- Let `next[j]` be the next index where `s[j] == s[i]` after `i`.
- The number of substrings that include `s[i]` is `(i - last[i]) * (next[i] - i)`, where:
    - `(i - last[i])` counts how many valid starting points there are for substrings that include `s[i]`.
    - `(next[i] - i)` counts how many valid ending points there are.

### Steps:
1. Traverse the string and maintain a last occurrence index for each character using a map.
2. Calculate the contribution of each character based on its last occurrence and the length of the string.
3. Sum the contributions to get the total appeal.

### C++ Implementation:

Here’s how you could implement this in C++:

```cpp
#include <iostream>
#include <vector>
#include <unordered_map>

class Solution {
public:
    long long appealSum(const std::string& s) {
        long long totalAppeal = 0;
        std::unordered_map<char, int> lastOccurrence; // To store last index of each character
        int n = s.size();

        for (int i = 0; i < n; ++i) {
            char c = s[i];
            // Last occurrence index of character c, default to -1 if not present
            int lastIndex = lastOccurrence.count(c) ? lastOccurrence[c] : -1;

            // Contribution of s[i] to total appeal
            // (i - lastIndex) gives number of segments that can start
            // that include s[i], and (n - i) gives number of segments that can end
            totalAppeal += (i - lastIndex) * (n - i);

            // Update last occurrence of the character
            lastOccurrence[c] = i;
        }

        return totalAppeal;
    }
};

int main() {
    Solution solution;
    std::string s = "abbca";
    std::cout << "Total Appeal of the string: " << solution.appealSum(s) << std::endl;
    return 0;
}
```

### Explanation of the Code:

1. **Data Structures:**
   - We use an `unordered_map<char, int>` to keep track of the last index where each character appeared.

2. **Main Logic:**
   - We iterate over each character in the string.
   - For each character, we determine its last occurrence.
   - We compute its contribution to the total appeal using the formula: `(i - lastIndex) * (n - i)`.
   - Finally, we update the `lastOccurrence` of the character.

3. **Efficiency:**
   - The overall time complexity is O(n) because we make a single pass through the string, and O(1) operations are done for map lookups and updates.

This implementation effectively counts and sums the total appeal of the string, adhering to the constraints provided by the problem statement.