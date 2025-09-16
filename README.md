# Problem-Trapping-Rain-Water-in-java
Difficulty: Hard
Topic: Two Pointers / Dynamic Programming

➤ Problem Description:

Given n non-negative integers representing an elevation map where the width of each bar is 1, compute how much water it can trap after raining.

Example:

Input: height = [0,1,0,2,1,0,1,3,2,1,2,1]
Output: 6


---

✅ Optimal Approach: Two Pointers

Use two pointers (left and right) to traverse from both ends.

Keep track of maxLeft and maxRight.

At each step, calculate trapped water based on the smaller side.


Time Complexity: O(n)
Space Complexity: O(1)

✅ Explanation of Key Steps

1. Two Pointers Approach:

Start with pointers at both ends.

Move the pointer with the smaller height because the trapped water depends on the smaller side.



2. Track Maximum Heights:

Keep updating maxLeft and maxRight while traversing.



3. Calculate Water:

At each step, calculate how much water can be trapped at that position by subtracting the current height from the max height seen so far.





---

✅ Test Cases to Try

✔ [4,2,0,3,2,5] → Output: 9
✔ [2,0,2] → Output: 2
✔ [3,0,1,3,0,5] → Output: 8

