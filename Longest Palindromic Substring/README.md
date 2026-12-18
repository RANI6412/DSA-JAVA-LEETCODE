# Longest Palindromic Substring

## Problem
Given a string `s`, find the longest substring that is a palindrome.

A palindrome is a string that reads the same forward and backward.

## Approach: Expand Around Center

- Consider each character as the center of a palindrome.
- Check for **odd-length palindromes** by taking `l = i` and `r = i`.
- Check for **even-length palindromes** by taking `l = i` and `r = i + 1`.
- Expand both pointers outward while the characters are equal.
- Update the maximum length (`maxi`) and starting index (`start`) whenever a longer palindrome is found.
- Return the longest palindromic substring using `substring()`.

## Complexity Analysis

- **Time Complexity:** O(n²) – Expanding around each possible center.
- **Space Complexity:** O(1) – Only a few variables are used.

## Key Concepts
- Two Pointers
- Expand Around Center
- String Manipulation
