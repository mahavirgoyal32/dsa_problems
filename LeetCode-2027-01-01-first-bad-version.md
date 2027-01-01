# LeetCode Daily – 2027-01-01

## 🧠 Problem #278 – **First Bad Version**
**Difficulty:** Easy  
**Link:** [LeetCode Problem](https://leetcode.com/problems/first-bad-version)

---

### 📝 Problem Description

You are a product manager and currently leading a team to develop a new product. Unfortunately, the latest version of your product fails the quality check. Since each version is developed based on the previous version, all the versions after a bad version are also bad.

Suppose you have n versions [1, 2, ..., n] and you want to find out the first bad one, which causes all the following ones to be bad.

You are given an API bool isBadVersion(version) which returns whether version is bad. Implement a function to find the first bad version. You should minimize the number of calls to the API.

 
Example 1:


Input: n = 5, bad = 4
Output: 4
Explanation:
call isBadVersion(3) -> false
call isBadVersion(5) -> true
call isBadVersion(4) -> true
Then 4 is the first bad version.


Example 2:


Input: n = 1, bad = 1
Output: 1


 
Constraints:


	1 <= bad <= n <= 231 - 1

---

### 💡 Solution (Language)

```cpp
// Paste your solution here


---

## AI Generated Solution

The "First Bad Version" problem on LeetCode is a classic problem that requires determining the first bad version of a product given a total number of versions. The problem is framed in such a way that we do not know which versions are good and which are bad, but we are provided with a function `isBadVersion(version)` that allows us to check if a specific version is bad or not.

### Problem Explanation

You are given:
- An integer `n`, the total number of versions.
- A function `isBadVersion(version)` which returns `true` if the version is bad and `false` otherwise.

The task is to implement a function `firstBadVersion(n: int) -> int` that returns the number of the first bad version.

### Important Notes
- The bad versions are contiguous; once a version is bad, all higher versions are also bad.
- The goal is to minimize the number of calls to `isBadVersion`.

### Solution Strategy
A binary search approach is ideal for this problem because:
1. We can efficiently narrow down the search space of versions.
2. The property of versions being contiguous allows us to decide the next half of the search space based on the result of `isBadVersion`.

### Steps Involved
1. Initialize two pointers: `left` set to 1 and `right` set to `n`.
2. While `left < right`, calculate the middle version `mid`.
3. Check if `mid` is a bad version:
   - If it is bad, then the first bad version must be at `mid` or to the left of `mid`, so set `right = mid`.
   - If it is not bad, the first bad version must be to the right of `mid`, so set `left = mid + 1`.
4. When `left` equals `right`, it indicates the position of the first bad version.

### C++ Implementation

Here is the C++ code that implements this approach:

```cpp
// Assuming isBadVersion is predefined
bool isBadVersion(int version);

class Solution {
public:
    int firstBadVersion(int n) {
        int left = 1, right = n;
        
        while (left < right) {
            int mid = left + (right - left) / 2; // Avoids potential overflow
            
            if (isBadVersion(mid)) {
                right = mid; // Narrow down to the left side
            } else {
                left = mid + 1; // Narrow down to the right side
            }
        }
        
        return left; // left and right converge to the first bad version
    }
};

// Example usage (if you define `isBadVersion`)
/*
bool isBadVersion(int version) {
    // This is just a stub for demonstration purposes.
    // Let's say versions 4 and above are bad
    return version >= 4;
}

int main() {
    Solution solution;
    int firstBad = solution.firstBadVersion(5); // Should return 4
    return 0;
}
*/
```

### Explanation of the Code
- We declare the function `firstBadVersion` which takes an integer `n` as input.
- Using a binary search, we repeatedly check the midpoint version and adjust our search bounds accordingly until `left` and `right` converge.
- Finally, we return `left` (or `right` as they converge to the same value) as it represents the index of the first bad version.

This solution is efficient with a time complexity of \(O(\log n)\), making it suitable even for large values of `n`.