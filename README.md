Two Sum

Platform: LeetCode

Language: Java

Topic: Array, HashMap

Problem Description

Given an array of integers "nums" and an integer "target", find two numbers in the array whose sum is equal to the target.

Return the indices of those two numbers.

Approach

I used a HashMap to solve this problem efficiently.

1. Create a HashMap to store numbers and their indices.
2. Traverse the array one element at a time.
3. Calculate the difference: "target - nums[i]".
4. Check whether the difference already exists in the HashMap.
5. If it exists, return the index of the previous number and the current index.
6. Otherwise, store the current number and its index in the HashMap.

Example

Input:

nums = [2, 7, 11, 15]
target = 9

Output:

[0, 1]

Explanation:

The numbers 2 and 7 add up to 9. Their indices are 0 and 1.

Complexity Analysis

- Time Complexity: O(n)
- Space Complexity: O(n)

Key Learning

Learned how to use HashMap to find elements efficiently without using nested loops.
