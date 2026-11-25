# LeetCode Daily – 2026-11-25

## 🧠 Problem #3934 – **Smallest Unique Subarray**
**Difficulty:** Hard  
**Link:** [LeetCode Problem](https://leetcode.com/problems/smallest-unique-subarray)

---

### 📝 Problem Description

You are given an integer array nums.

Find the minimum length of a subarray that is not identical to any other subarray in nums.

Return an integer denoting the minimum possible length of such a subarray.

Two subarrays are considered identical if they have the same length and the same elements in corresponding positions.

 
Example 1:


Input: nums = [3,3,3]

Output: 3

Explanation:


	Subarrays of length 1: [3] &rarr; appears 3 times
	Subarrays of length 2: [3, 3] &rarr; appears 2 times
	Subarrays of length 3: [3, 3, 3] &rarr; appears once


The subarray [3, 3, 3] is unique, so the smallest unique subarray length is 3.


Example 2:


Input: nums = [2,1,2,3,3]

Output: 1

Explanation:

Subarrays of length 1:


	[2] &rarr; appears 2 times
	[1] &rarr; appears once
	[3] &rarr; appears 2 times

The subarray [1] is unique, so the smallest unique subarray length is 1.

Example 3:


Input: nums = [1,1,2,2,1]

Output: 2

Explanation:

Subarrays of length 1:


	[1] &rarr; appears 3 times
	[2] &rarr; appears 2 times


Subarrays of length 2:


	[1, 1] &rarr; appears once
	[1, 2] &rarr; appears once
	[2, 2] &rarr; appears once
	[2, 1] &rarr; appears once

There is at least one subarray of length 2 that is unique, so the smallest unique subarray length is 2.

 
Constraints:


	1 <= nums.length <= 105
	1 <= nums[i] <= 105

---

### 💡 Solution (Language)

```cpp
// Paste your solution here


---

## AI Generated Solution

To tackle the problem "Smallest Unique Subarray," we need to find the smallest subarray that contains all unique elements from the input array of integers.

### Problem Breakdown
1. **Understand Uniqueness**: We need to find a subarray where all integers are unique.
2. **Constraints**: The subarray's size should be minimized.
3. **Optimal Approach**: To accomplish this, we can use the "sliding window" technique combined with a hash map to keep track of the counts of the elements in the current window of consideration.

### Approach
1. **Sliding Window Technique**: We will maintain a window defined by two pointers (`start` and `end`). 
2. **Using a Hash Map**: This map will hold the counts of elements in the current window. 
3. **Expanding the Window**: Move the `end` pointer to include more elements until we hit a duplicate.
4. **Contracting the Window**: When we have duplicates, move the `start` pointer to minimize the window until all elements remaining in the window are unique.
5. **Tracking Minimum Size**: While updating the window, we'll also keep track of the size of the current unique window and compare it to previously recorded minimum sizes.

### Implementation

Here is the C++ code for the solution based on the aforementioned approach:

```cpp
#include <vector>
#include <unordered_map>
#include <climits>

using namespace std;

class Solution {
public:
    int smallestUniqueSubarray(vector<int>& nums) {
        unordered_map<int, int> count;
        int start = 0;
        int minSize = INT_MAX;
        int uniqueCount = 0;

        for (int end = 0; end < nums.size(); ++end) {
            // Add the current element to the window
            if (count[nums[end]] == 0) {
                uniqueCount++;
            }
            count[nums[end]]++;

            // Shrink the window until it's no longer unique
            while (uniqueCount == (end - start + 1)) {
                // Update the minimum size for unique window
                minSize = min(minSize, end - start + 1);
                
                // Remove the starting element from the window
                count[nums[start]]--;
                if (count[nums[start]] == 0) {
                    uniqueCount--;
                }
                start++;
            }
        }
        
        return minSize == INT_MAX ? -1 : minSize; // If no subarray found, return -1
    }
};
```

### Explanation of the Code
1. **Initialization**:
   - We use an unordered map `count` to map elements to their count in the current window.
   - Variables `start`, `minSize`, and `uniqueCount` help manage the boundaries of our sliding window.
   
2. **Expanding the Window**:
   - We iterate over the array using `end`. For each `nums[end]`, we increase its count in the map.
   - If this is the first occurrence of `nums[end]` (count was 0 before incrementing), we increase the `uniqueCount`.

3. **Contracting the Window**:
   - While the window has all unique elements (`uniqueCount == (end - start + 1)`), we check its size and possibly update `minSize`.
   - We then try to make the window smaller by moving the `start` pointer and updating our counts accordingly.

4. **Final Result**:
   - After processing all elements, we return the `minSize` found. If it stayed at `INT_MAX`, it means no unique subarray was found, hence return `-1`.

### Complexity Analysis
- **Time Complexity**: O(N), where N is the length of the input array. Each element is processed at most twice (once by `end` and once by `start`).
- **Space Complexity**: O(K), where K is the number of unique elements stored in the hash map (which can be up to N in the worst case). 

This solution effectively finds the smallest unique subarray using efficient techniques, suitable for the input constraints of the problem.