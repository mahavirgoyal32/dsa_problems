# LeetCode Daily – 2027-01-02

## 🧠 Problem #1796 – **Second Largest Digit in a String**
**Difficulty:** Easy  
**Link:** [LeetCode Problem](https://leetcode.com/problems/second-largest-digit-in-a-string)

---

### 📝 Problem Description

Given an alphanumeric string s, return the second largest numerical digit that appears in s, or -1 if it does not exist.

An alphanumeric string is a string consisting of lowercase English letters and digits.

 
Example 1:


Input: s = &quot;dfa12321afd&quot;
Output: 2
Explanation: The digits that appear in s are [1, 2, 3]. The second largest digit is 2.


Example 2:


Input: s = &quot;abc1111&quot;
Output: -1
Explanation: The digits that appear in s are [1]. There is no second largest digit. 


 
Constraints:


	1 <= s.length <= 500
	s consists of only lowercase English letters and digits.

---

### 💡 Solution (Language)

```cpp
// Paste your solution here


---

## AI Generated Solution

To solve the problem of finding the second largest digit in a string, we can follow a straightforward approach. We'll iterate through the string, keep track of the highest and the second highest digits we've encountered. 

### Problem Breakdown
1. **Input**: A string that may contain digits and non-digit characters.
2. **Output**: The second largest digit found in the string. If there is no second largest digit, we return -1.

### Steps to Solve the Problem:
1. Initialize two variables, `first` and `second`, to keep track of the largest and second largest digits, respectively.
2. Iterate over each character in the string:
   - Check if the character is a digit.
   - Convert the character to its corresponding integer value.
   - Update `first` and `second` accordingly.
3. After iterating through the string, if `second` is still -1, it means we couldn't find a valid second largest digit, so we return -1.
4. If we have found a second largest digit, return its value.

### C++ Solution
Here’s the C++ code that implements the above logic:

```cpp
#include <iostream>
#include <string>
#include <algorithm>

class Solution {
public:
    int secondHighest(std::string s) {
        int first = -1, second = -1;

        for (char c : s) {
            // Check if character is a digit
            if (isdigit(c)) {
                int digit = c - '0'; // Convert character to its integer value

                // Update first and second largest digits
                if (digit > first) {
                    second = first; // update second to be the previous first
                    first = digit;  // update first to be the new largest
                } else if (digit > second && digit < first) {
                    second = digit; // update second only if digit is between first and second
                }
            }
        }

        return second; // returns -1 if second wasn't updated
    }
};

int main() {
    Solution solution;
    std::string input = "abc123432";
    std::cout << "Second largest digit: " << solution.secondHighest(input) << std::endl;
    return 0;
}
```

### Explanation of the Code:
- We define a class `Solution` with a method `secondHighest` that takes a string `s`.
- We initialize `first` and `second` both to -1. These will hold the largest and second largest digits, respectively.
- We loop over each character in the string. If the character is a digit, we convert it into an integer (`digit = c - '0'`).
- We compare `digit` with `first`:
  - If `digit` is greater than `first`, we update `second` to the value of `first`, and then update `first` to the new `digit`.
  - If `digit` is not greater than `first` but is greater than `second`, we update `second` only.
- Finally, we return `second`. If no second largest digit has been found, `return` will yield -1.

### Complexity Analysis:
- **Time Complexity**: O(n), where n is the length of the string. We traverse the string once.
- **Space Complexity**: O(1) since we are using a fixed amount of extra space.

This solution efficiently finds the second largest digit in a string while handling the edge cases gracefully.