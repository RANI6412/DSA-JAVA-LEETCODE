# Longest Substring Without Repeating Characters

**LeetCode Problem:** 3

## Problem Description
Given a string `s`, find the length of the longest substring without repeating characters.

## Approach: Sliding Window + HashSet

- Use two pointers, `left` and `right`, to maintain a sliding window.
- Use a HashSet to store unique characters.
- Move the `right` pointer through the string.
- If a duplicate character is found, remove characters from the left until the duplicate is removed.
- Add the current character to the HashSet.
- Calculate the current window length and update the maximum length.

## Example

**Input:** `s = "abcabcbb"`

**Output:** `3`

**Explanation:** The longest substring without repeating characters is `"abc"`, with a length of 3.

## Complexity Analysis

- **Time Complexity:** O(n)
- **Space Complexity:** O(min(n, k)), where k is the character set size.

## Concepts Used
- Sliding Window
- Two Pointers
- HashSet
- String Manipulation
