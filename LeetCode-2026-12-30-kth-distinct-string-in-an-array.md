# LeetCode Daily – 2026-12-30

## 🧠 Problem #2053 – **Kth Distinct String in an Array**
**Difficulty:** Easy  
**Link:** [LeetCode Problem](https://leetcode.com/problems/kth-distinct-string-in-an-array)

---

### 📝 Problem Description

A distinct string is a string that is present only once in an array.

Given an array of strings arr, and an integer k, return the kth distinct string present in arr. If there are fewer than k distinct strings, return an empty string &quot;&quot;.

Note that the strings are considered in the order in which they appear in the array.

 
Example 1:


Input: arr = [&quot;d&quot;,&quot;b&quot;,&quot;c&quot;,&quot;b&quot;,&quot;c&quot;,&quot;a&quot;], k = 2
Output: &quot;a&quot;
Explanation:
The only distinct strings in arr are &quot;d&quot; and &quot;a&quot;.
&quot;d&quot; appears 1st, so it is the 1st distinct string.
&quot;a&quot; appears 2nd, so it is the 2nd distinct string.
Since k == 2, &quot;a&quot; is returned. 


Example 2:


Input: arr = [&quot;aaa&quot;,&quot;aa&quot;,&quot;a&quot;], k = 1
Output: &quot;aaa&quot;
Explanation:
All strings in arr are distinct, so the 1st string &quot;aaa&quot; is returned.


Example 3:


Input: arr = [&quot;a&quot;,&quot;b&quot;,&quot;a&quot;], k = 3
Output: &quot;&quot;
Explanation:
The only distinct string is &quot;b&quot;. Since there are fewer than 3 distinct strings, we return an empty string &quot;&quot;.


 
Constraints:


	1 <= k <= arr.length <= 1000
	1 <= arr[i].length <= 5
	arr[i] consists of lowercase English letters.

---

### 💡 Solution (Language)

```cpp
// Paste your solution here


---

## AI Generated Solution

Certainly! Let's solve the LeetCode problem titled "Kth Distinct String in an Array" step by step, including the explanation of the solution.

### Problem Statement
You are given an array of strings `arr` and an integer `k`. Your task is to find the **k-th distinct string** in the array. A distinct string is defined as a string that appears at least once in the array, but only once.

If there is no such string, return an empty string `""`. The strings in the array can be in any order.

### Example
For example, given the array `["d", "b", "c", "b", "d"]` and `k = 1`, the k-th distinct string would be `"c"` since it is the first string that appears only once.

### Approach
1. **Use a Hash Table**: We will use a hash map (or unordered map in C++) to count the occurrences of each string in the array.
2. **Collect Distinct Strings**: Iterate over the array and collect strings that have exactly one occurrence into a separate list.
3. **Return the Result**: Check if the size of the list of distinct strings is less than `k`. If it is, return an empty string. Otherwise, return the k-th distinct string.

### C++ Implementation

Here is how we can implement this solution in C++:

```cpp
#include <iostream>
#include <vector>
#include <unordered_map>
#include <string>

using namespace std;

string kthDistinct(vector<string>& arr, int k) {
    unordered_map<string, int> countMap;

    // Step 1: Count occurrences of each string
    for (const string& str : arr) {
        countMap[str]++;
    }

    // Step 2: Collect distinct strings
    vector<string> distinctStrings;
    for (const string& str : arr) {
        if (countMap[str] == 1) {
            distinctStrings.push_back(str);
        }
    }

    // Step 3: Return the k-th distinct string
    if (k > distinctStrings.size()) {
        return ""; // There aren't enough distinct strings
    }

    return distinctStrings[k - 1]; // k-th is at index k-1
}

int main() {
    vector<string> arr = {"d", "b", "c", "b", "d"};
    int k = 1;
    cout << kthDistinct(arr, k) << endl; // Output: "c"
    return 0;
}
```

### Explanation of the Code
1. We include necessary libraries for input/output, vectors, unordered maps, and strings.
2. The function `kthDistinct` takes a vector of strings and an integer `k` as parameters.
3. We declare an unordered map `countMap` to store each string and its count.
4. We iterate over each string in the input array `arr`, incrementing its count in `countMap`.
5. After counting the occurrences, we create a new vector `distinctStrings` and fill it with strings from the original array that appear exactly once.
6. Finally, we check if the number of distinct strings is less than `k`. If true, we return an empty string. Otherwise, we return the string located at index `k-1`.

### Time Complexity
- The time complexity is O(n) where n is the number of strings in the input array. This is because we make a single pass to count occurrences and another pass to collect distinct strings.

### Space Complexity
- The space complexity is O(n) in the worst case, where all strings are distinct.

This solution is efficient and straightforward, making use of a hash map for counting and a vector for storing the distinct strings.