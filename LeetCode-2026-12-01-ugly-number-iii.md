# LeetCode Daily – 2026-12-01

## 🧠 Problem #1201 – **Ugly Number III**
**Difficulty:** Medium  
**Link:** [LeetCode Problem](https://leetcode.com/problems/ugly-number-iii)

---

### 📝 Problem Description

An ugly number is a positive integer that is divisible by a, b, or c.

Given four integers n, a, b, and c, return the nth ugly number.

 
Example 1:


Input: n = 3, a = 2, b = 3, c = 5
Output: 4
Explanation: The ugly numbers are 2, 3, 4, 5, 6, 8, 9, 10... The 3rd is 4.


Example 2:


Input: n = 4, a = 2, b = 3, c = 4
Output: 6
Explanation: The ugly numbers are 2, 3, 4, 6, 8, 9, 10, 12... The 4th is 6.


Example 3:


Input: n = 5, a = 2, b = 11, c = 13
Output: 10
Explanation: The ugly numbers are 2, 4, 6, 8, 10, 11, 12, 13... The 5th is 10.


 
Constraints:


	1 <= n, a, b, c <= 109
	1 <= a * b * c <= 1018
	It is guaranteed that the result will be in range [1, 2 * 109].

---

### 💡 Solution (Language)

```cpp
// Paste your solution here


---

## AI Generated Solution

The problem "Ugly Number III" requires us to determine the k-th ugly number that can be formed using the prime factors `a`, `b`, and `c`. An ugly number is defined as a number whose only prime factors are `a`, `b`, and `c`, and it must be positive.

We can solve this problem using a binary search approach. The key idea is to count how many ugly numbers exist up to a given number `x`. We can count ugly numbers using the principle of inclusion-exclusion.

Here’s how we can break down the solution:

1. **Count Function**: Create a helper function to count how many ugly numbers are less than or equal to a given number `x`. This can be done using the least common multiple (LCM) of the given primes.

2. **Binary Search**: Use binary search on the range from `1` to a large enough number to find the smallest number for which the count of ugly numbers is at least `k`.

### Code Implementation

Here's how you might implement this in C++:

```cpp
#include <iostream>
#include <algorithm>

using namespace std;

// Function to compute the greatest common divisor (GCD)
long long gcd(long long a, long long b) {
    return b == 0 ? a : gcd(b, a % b);
}

// Function to compute the least common multiple (LCM)
long long lcm(long long a, long long b) {
    return a / gcd(a, b) * b;
}

// Function to count the number of ugly numbers less than or equal to x
long long countUglyNumbers(long long x, long long a, long long b, long long c) {
    long long ab = lcm(a, b);
    long long ac = lcm(a, c);
    long long bc = lcm(b, c);
    long long abc = lcm(ab, c);
    
    return x / a + x / b + x / c - x / ab - x / ac - x / bc + x / abc;
}

// Main function to find the k-th ugly number
int nthUglyNumber(int n, int a, int b, int c) {
    long long left = 1;
    long long right = 2 * 1e18; // A generous upper bound

    while (left < right) {
        long long mid = left + (right - left) / 2;
        if (countUglyNumbers(mid, a, b, c) < n) {
            left = mid + 1; // Increase the lower bound
        } else {
            right = mid; // Decrease the upper bound
        }
    }
    return left; // left is the answer
}

int main() {
    int n = 3;    // 3rd ugly number
    int a = 2;    // prime factor
    int b = 3;    // prime factor
    int c = 5;    // prime factor
    
    cout << "The " << n << "-th ugly number is: " << nthUglyNumber(n, a, b, c) << endl;
    return 0;
}
```

### Explanation of the Code

1. **GCD and LCM Functions**: We first define functions to compute the greatest common divisor (GCD) and least common multiple (LCM). These are crucial for counting numbers divisible by the combinations of `a`, `b`, and `c`.

2. **Count Function**: `countUglyNumbers` counts how many numbers are less than or equal to `x`. It uses the principle of inclusion-exclusion to account for overlaps between multiples of `a`, `b`, and `c`.

3. **Binary Search**: The binary search loop finds the smallest integer for which the count of ugly numbers is at least `n`. We start from 1 and search up to `2 * 10^18`, which is significantly larger than any possible value for the k-th ugly number under our constraints.

4. **Output the Result**: Finally, we output the result of the k-th ugly number.

This approach is efficient and works well for the problem constraints provided by the LeetCode problem statement. The counting of ugly numbers leverages mathematical properties, ensuring our solution runs efficiently even for larger values of `n`.