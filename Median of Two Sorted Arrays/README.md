# Median of Two Sorted Arrays

## Problem
Given two sorted integer arrays `nums1` and `nums2`, find the median of the two sorted arrays.

## Approach: Two Pointer Technique (Merge)

1. Create a new array to store the merged elements.
2. Use three pointers:
   - `i` to traverse `nums1`.
   - `j` to traverse `nums2`.
   - `k` to insert elements into the merged array.
3. Compare elements from both arrays and insert the smaller element into the merged array.
4. Copy the remaining elements from either array.
5. Calculate the median:
   - If the total length is odd, return the middle element.
   - If the total length is even, return the average of the two middle elements.

## Complexity Analysis

- **Time Complexity:** O(n + m) – Each element is traversed once.
- **Space Complexity:** O(n + m) – Extra array is used to store merged elements.

## Key Concepts
- Two Pointers
- Merging Two Sorted Arrays
- Array Traversal
- Median Calculation
