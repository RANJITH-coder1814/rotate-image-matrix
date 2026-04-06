🔄 Rotate Image (LeetCode 48)

📌 Problem

Given an n x n 2D matrix representing an image, rotate the image by 90 degrees (clockwise).

You must rotate the image in-place

Do not use extra space

🧠 Approach

The rotation can be done in 2 steps:

Transpose the matrix
Convert rows → columns
Reverse each row
This gives the final rotated matrix
