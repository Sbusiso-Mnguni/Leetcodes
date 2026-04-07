This project implements a solution to the classic Two Sum problem in C.

Given an array of integers and a target value, the program finds two indices such that the numbers at those indices add up to the target.
Approach

This implementation uses a brute-force method:

Iterate through all possible pairs in the array
Check if their sum equals the target
Return the indices when a match is found

Algorithm
Loop through the array using index i
For each i, loop through the remaining elements using index j

Check if:

nums[i] + nums[j] == target
If true:
Store indices in a dynamically allocated array
Return the result
If no solution is found:
Return NULL
