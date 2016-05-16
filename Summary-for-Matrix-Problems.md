9 problems in total

## Spiral Matrix

[Problem 54 Spiral Matrix]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/matrix/Problem54_SpiralMatrix.java)

[Problem 59 Spiral Matrix 2]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/matrix/Problem59_SpiralMatrix2.java)

#### Key Points:
1. One big difference between two problems is that in the first question the matrix could be square or rectangle, the second one will be a square. For square, the last step is to process only one element. But for rectangle, a line will be left for the last step.
2. Need to track the round number so can be used to determine boundaries

## Search in Matrix

[Problem 74 Search 2D Matrix]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/matrix/Problem74_Search2DMatrix.java)

#### Key Points:
Binary Search

[Problem 240 Search 2D Matrix 2]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/matrix/Problem240_Search2DMatrix2.java)

#### Key Points:
1. Starting from top right corner
2. Staircase walk

## Other Problems

[Problem 36 Validate Sudoku]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/matrix/Problem36_ValidateSudoku.java)

#### Key Points:
1) Column 2) Row 3) 3 X 3 Matrix

[Problem 48 Rotate Image]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/matrix/Problem48_RotateImage.java)

#### Key Points:
Diagonal Swap + Upside Down Swap

[Problem 73 Set Matrix Zeroes]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/matrix/Problem73_SetMatrixZeroes.java)

#### Key Points:
1. Check whether column 1 and row 1 has zeroes
2. Mark any OTHER zeroes in the matrix (x, y ordinates) on column 1 and row 1
3. Set zeroes based on the marks (except for column 1 and row 1)
4. Last step, set zeroes for column 1 and row 1 if they have any

[Problem 286 Walls and Gates](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/matrix/Problem286_WallsAndGates.java)