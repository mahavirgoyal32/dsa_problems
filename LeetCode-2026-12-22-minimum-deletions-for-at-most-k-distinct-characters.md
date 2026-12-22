# LeetCode Daily – 2026-12-22

## 🧠 Problem #3545 – **Minimum Deletions for At Most K Distinct Characters**
**Difficulty:** Easy  
**Link:** [LeetCode Problem](https://leetcode.com/problems/minimum-deletions-for-at-most-k-distinct-characters)

---

### 📝 Problem Description

You are given a string s consisting of lowercase English letters, and an integer k.

Your task is to delete some (possibly none) of the characters in the string so that the number of distinct characters in the resulting string is at most k.

Return the minimum number of deletions required to achieve this.

 
Example 1:


Input: s = &quot;abc&quot;, k = 2

Output: 1

Explanation:


	s has three distinct characters: &#39;a&#39;, &#39;b&#39; and &#39;c&#39;, each with a frequency of 1.
	Since we can have at most k = 2 distinct characters, remove all occurrences of any one character from the string.
	For example, removing all occurrences of &#39;c&#39; results in at most k distinct characters. Thus, the answer is 1.



Example 2:


Input: s = &quot;aabb&quot;, k = 2

Output: 0

Explanation:


	s has two distinct characters (&#39;a&#39; and &#39;b&#39;) with frequencies of 2 and 2, respectively.
	Since we can have at most k = 2 distinct characters, no deletions are required. Thus, the answer is 0.



Example 3:


Input: s = &quot;yyyzz&quot;, k = 1

Output: 2

Explanation:


	s has two distinct characters (&#39;y&#39; and &#39;z&#39;) with frequencies of 3 and 2, respectively.
	Since we can have at most k = 1 distinct character, remove all occurrences of any one character from the string.
	Removing all &#39;z&#39; results in at most k distinct characters. Thus, the answer is 2.



 
Constraints:


	1 <= s.length <= 16
	1 <= k <= 16
	s consists only of lowercase English letters.

---

### 💡 Solution (Language)

```cpp
// Paste your solution here


---

## AI Generated Solution

The problem "Minimum Deletions for At Most K Distinct Characters" prompts us to determine the minimum number of deletions required from a string such that the resulting string has at most `k` distinct characters.

### Problem Breakdown:
1. **Input**: A string `s` and an integer `k`.
2. **Output**: The minimum number of deletions required from `s` to make sure that there are at most `k` distinct characters remaining.

### Approach:
To solve this problem, we can use a frequency map (or dictionary) to count occurrences of each character in the string. Here's a step-by-step breakdown of the solution:

1. **Count Character Frequencies**: Use a hash map (or `unordered_map` in C++) to count how often each character appears.

2. **Check Distinct Characters**: If the number of distinct characters is less than or equal to `k`, the answer is `0` (no deletions are needed).

3. **Sort Frequencies**: If there are more than `k` distinct characters, sort the frequencies in ascending order. The reason for sorting is that to minimize deletions, it's best to delete characters with the lowest frequency first.

4. **Calculate Minimum Deletions**: Start deleting characters with the lowest frequencies until you have at most `k` distinct characters left. Keep track of the total deletions needed during this process.

### C++ Implementation:
Here’s the C++ code that implements the above logic:

```cpp
#include <unordered_map>
#include <vector>
#include <algorithm>
#include <string>

using namespace std;

class Solution {
public:
    int minDeletions(string s, int k) {
        unordered_map<char, int> charFrequency;
        
        // Step 1: Calculate character frequencies
        for (char c : s) {
            charFrequency[c]++;
        }
        
        // If the number of distinct characters is <= k, return 0
        if (charFrequency.size() <= k) {
            return 0;
        }
        
        // Step 2: Create a vector to store frequencies
        vector<int> frequencies;
        for (auto& entry : charFrequency) {
            frequencies.push_back(entry.second);
        }
        
        // Step 3: Sort frequencies in ascending order
        sort(frequencies.begin(), frequencies.end());
        
        // Step 4: Calculate minimum deletions
        int deletions = 0;
        int excessDistinctChars = frequencies.size() - k;

        // We need to remove `excessDistinctChars` with the smallest frequencies
        for (int i = 0; i < excessDistinctChars; i++) {
            deletions += frequencies[i]; // Remove the entire count of these characters
        }
        
        return deletions; // Return the total deletions required
    }
};
```

### Explanation of Code:
1. **Frequency Count**: We use a loop to populate `charFrequency`, a hashmap where each character in the string maps to its count.
2. **Distinct Check**: If the size of `charFrequency` is less than or equal to `k`, we return `0`.
3. **Vector of Frequencies**: We then extract the frequencies into a vector for sorting and further manipulation.
4. **Sorting**: We sort the vector of frequencies so we can easily access the lower frequencies.
5. **Deletion Calculation**: We loop through the first `excessDistinctChars` frequencies, summing them up to track the total deletions needed. The result is returned as the final output.

### Time Complexity:
The overall time complexity of the solution is \(O(n + m \log m)\), where \(n\) is the length of the string `s` and \(m\) is the number of distinct characters (which can be at most 26 for lowercase letters). The sorting step is where the logarithmic factor comes from.