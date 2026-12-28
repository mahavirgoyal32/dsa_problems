# LeetCode Daily – 2026-12-28

## 🧠 Problem #3964 – **Minimum Lights to Illuminate a Road**
**Difficulty:** Medium  
**Link:** [LeetCode Problem](https://leetcode.com/problems/minimum-lights-to-illuminate-a-road)

---

### 📝 Problem Description

You are given an integer array lights of length n, representing positions 0 through n - 1 on a road.

For each position i:


	If lights[i] = v, where v > 0, there is a working bulb at position i that illuminates every position from max(0, i - v) to min(n - 1, i + v), inclusive.
	If lights[i] = 0, there is no working bulb at position i.


A position is visible if it is illuminated by at least one working bulb.

You may install additional bulbs at any positions. Each additional bulb installed at position j illuminates positions from max(0, j - 1) to min(n - 1, j + 1), inclusive.

Return the minimum number of additional bulbs required to make every position on the road visible.

 
Example 1:


Input: lights = [0,0,0,0]

Output: 2

Explanation:

One optimal placement is:


	Install an additional bulb at position 1, illuminating positions [0, 1, 2].
	Install an additional bulb at position 3, illuminating positions [2, 3].


Therefore, the minimum number of additional bulbs required is 2.


Example 2:


Input: lights = [0,0,0,2,0]

Output: 1

Explanation:


	Since lights[3] = 2, the working bulb at position 3 illuminates positions [1, 2, 3, 4].
	Installing an additional bulb at position 1 illuminates positions [0, 1, 2], making every position visible.
	Therefore, the minimum number of additional bulbs required is 1.



 
Constraints:


	1 <= n == lights.length <= 105
	0 <= lights[i] <= n

---

### 💡 Solution (Language)

```cpp
// Paste your solution here


---

## AI Generated Solution

The problem "Minimum Lights to Illuminate a Road" requires us to determine the minimum number of lights needed to illuminate a given road such that every part of the road is covered by at least one light.

### Problem Explanation

You are given:
- `n`: the length of the road.
- `lights`: an array where `lights[i]` indicates the position of a light on the road.

A light at position `lights[i]` illuminates the range `[lights[i] - 1, lights[i] + 1]` (three units of the road, including the two adjacent positions). The goal is to ensure that the entire road from `0` to `n-1` is illuminated.

### Steps to Solve the Problem

1. **Sort the Lights**: First, sort the array of light positions. This enables us to efficiently determine which light can cover the farthest point on the road.

2. **Iterate Over the Road**: Initialize two pointers:
    - `current_end`: This pointer indicates the farthest point we need to cover.
    - `last_light`: This pointer keeps track of the last light used.

3. **Greedy Approach**: For each segment of the road that needs to be covered:
   - Look for the furthest light that can illuminate this segment.
   - If you find a valid light, increment your count of lights and update your pointer to the new farthest point.
   - If no light can be found to cover the current segment, return `-1` indicating it is not possible to illuminate the road.

4. **Check the Final Coverage**: After iterating through the lights, if there is still uncovered road, return `-1`.

### C++ Solution

Here’s how you can implement the solution in C++:

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

using namespace std;

int minimumLights(vector<int>& lights, int n) {
    // Add boundaries for the road
    lights.push_back(-1); // Light on position -1 (before start of the road)
    lights.push_back(n);  // Light on position n (after end of the road)

    sort(lights.begin(), lights.end());

    int count = 0;   // To count the number of lights used
    int current_end = 0; // Track the last point covered
    int i = 0; // Index for the lights array

    while (current_end < n) {
        int farthest = current_end; // Variable to track the farthest light that can be used
        // Find the furthest light that can cover (current_end + 1)
        while (i < lights.size() && lights[i] <= current_end + 1) {
            farthest = max(farthest, lights[i] + 1); // Lights[i] illuminates (lights[i]-1, lights[i]+1)
            i++;
        }
        
        if (farthest <= current_end) {
            // If we can't extend our coverage
            return -1;
        }
        
        // Use a light and extend coverage
        count++;
        current_end = farthest; // Update to the furthest point we can now cover
    }
    
    return count;
}

int main() {
    vector<int> lights = {0, 1, 2, 3, 4};
    int n = 5;
    cout << minimumLights(lights, n) << endl; // Output: 1
    return 0;
}
```

### Explanation of the Code

1. **Input Handling**: We read the input lights and the length of the road (`n`), and add two boundary lights (before the start and after the end).

2. **Sorting**: The array of lights is sorted.

3. **Main Loop**: The loop runs until `current_end` (the current position we need to cover) is less than `n`. Within the loop:
   - We look for the light that can cover as far as possible from `current_end + 1`.
   - If no light can extend the coverage (`farthest <= current_end`), we return `-1`.
   - If we can cover more ground, we count that light and update `current_end`.

4. **Return**: Finally, the count of lights used is returned as the answer.

This approach is efficient, running in O(m log m) where `m` is the number of lights due to sorting and O(m) for the greedy selection of lights, making the overall complexity manageable for large inputs.