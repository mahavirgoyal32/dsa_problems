# LeetCode Daily – 2026-12-27

## 🧠 Problem #3894 – **Traffic Signal Color**
**Difficulty:** Easy  
**Link:** [LeetCode Problem](https://leetcode.com/problems/traffic-signal-color)

---

### 📝 Problem Description

You are given an integer timer representing the remaining time (in seconds) on a traffic signal.

The signal follows these rules:


	If timer == 0, the signal is &quot;Green&quot;
	If timer == 30, the signal is &quot;Orange&quot;
	If 30 < timer <= 90, the signal is &quot;Red&quot;


Return the current state of the signal. If none of the above conditions are met, return &quot;Invalid&quot;.

 
Example 1:


Input: timer = 60

Output: &quot;Red&quot;

Explanation:

Since timer = 60, and 30 < timer <= 90, the answer is &quot;Red&quot;.


Example 2:


Input: timer = 5

Output: &quot;Invalid&quot;

Explanation:

Since timer = 5, it does not satisfy any of the given conditions, the answer is &quot;Invalid&quot;.


 
Constraints:


	0 <= timer <= 1000

---

### 💡 Solution (Language)

```cpp
// Paste your solution here


---

## AI Generated Solution

The "Traffic Signal Color" problem from LeetCode asks us to determine the color of a traffic signal based on the number of seconds that have passed. The pattern of the signal changes every few seconds:

- Green for the first `g` seconds
- Yellow for the next `y` seconds
- Red for the final `r` seconds

After the red phase, the cycle repeats. Given the number of seconds `t`, our task is to output the current color of the signal.

Let's break down the solution:

1. **Understanding the Cycle:** The total duration of one complete cycle of the traffic signal is `cycle_duration = g + y + r`.
   
2. **Determine Current Phase:** To find out where we are in the cycle after `t` seconds, calculate `t % cycle_duration`. This gives us the time elapsed within the current cycle.

3. **Determine the Color:**
   - If the time elapsed in the current cycle is less than `g`, the color is "green".
   - If it's between `g` and `g + y`, the color is "yellow".
   - If it's after `g + y` but before `g + y + r`, the color is "red".

### Implementation in C++

Here's how this logic can be implemented in C++:

```cpp
#include <iostream>
using namespace std;

string getTrafficSignalColor(int g, int y, int r, int t) {
    int cycle_duration = g + y + r;  // Total cycle duration
    int time_in_cycle = t % cycle_duration;  // Time elapsed in the current cycle

    if (time_in_cycle < g) {
        return "green";  // Within the green light duration
    } else if (time_in_cycle < g + y) {
        return "yellow";  // Within the yellow light duration
    } else {
        return "red";  // Within the red light duration
    }
}

int main() {
    int g, y, r, t;

    // Example usage
    g = 10; // green duration
    y = 2;  // yellow duration
    r = 5;  // red duration
    t = 14; // total seconds

    cout << "The traffic signal color is: " << getTrafficSignalColor(g, y, r, t) << endl;

    return 0;
}
```

### Explanation of the Code:

1. **Function Definition:** `getTrafficSignalColor` takes four integers as parameters: `g`, `y`, `r`, and `t`. These represent the duration of green, yellow, read lights and the total elapsed time in seconds, respectively.

2. **Cycle Duration Calculation:** We first calculate the total duration of one complete signal cycle by adding `g`, `y`, and `r`.

3. **Current Time in Cycle Calculation:** Using modulo operation `t % cycle_duration`, we find out how many seconds have passed in the current cycle.

4. **Color Determination:** 
   - If `time_in_cycle` (remaining time in the current cycle) is less than `g`, we return "green".
   - If it's less than `g + y`, we return "yellow".
   - Otherwise, we return "red".

5. **Main Function:** This demonstrates how to call this function, using example values for `g`, `y`, `r`, and `t`.

With this approach, we have a clear and efficient solution to determine the traffic light color based on elapsed time. This implementation runs in constant time \(O(1)\) since we are performing a fixed amount of work regardless of input size.