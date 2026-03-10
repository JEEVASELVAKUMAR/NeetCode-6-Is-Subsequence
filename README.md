# Subsequence Checker (Java)

## Overview

This project contains a Java program that determines whether a string **s** is a subsequence of another string **t**.

A **subsequence** is created by removing some characters from a string without changing the relative order of the remaining characters.

For example:

* "ace" is a subsequence of "abcde"
* "aec" is not a subsequence because the order of characters changes.

## Example

Input:
s = "node"
t = "neetcode"

Output:
true

Explanation:
The characters **n → o → d → e** appear in the same order in "neetcode".

## Approach

The solution uses the **Two Pointer Technique**.

1. Initialize two pointers for both strings.
2. Compare characters from string **s** and **t**.
3. If characters match, move both pointers.
4. If not, move the pointer of **t** only.
5. If all characters of **s** are matched in order, then **s** is a subsequence of **t**.

## Time Complexity

O(n)
Where **n** is the length of string **t**.

## Space Complexity

O(1)

## Concepts Used

* String manipulation
* Two pointer technique
* Iteration
* Conditional logic
