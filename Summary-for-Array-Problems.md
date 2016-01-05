***
### Fixed Sum Problems

[Problem 1 Two Sum](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/array/Problem1_TwoSum.java)

Algorithm: Use a hash map to store the residual (sum - current value). 

Time Complexity: O(n), Space Complexity: O(n).

[Problem 15 Three Sum](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/array/Problem15_3Sum.java)

Algorithm: Sort the array first; Use two pointers: one at the beginning and the other at the end; Move two pointers towards the middle. 

Time Complexity: O(n2), Space Complexity: O(1).

[Problem 16 Three Sum Closet](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/array/Problem16_3SumClosest.java)

Algorithm: Sort the array first; Use two pointers: one at the beginning and the other at the end; Move two pointers towards the middle. 

Time Complexity: O(n2), Space Complexity: O(1).

[Problem 18 Four Sum]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/array/Problem18_4Sum.java)

Algorithm: Use a dictionary to store pairs with the same sum; Traverse the array to fill up the dictionary; Traverse the dictionary values and put matching pairs into a set. 

Time Complexity: O(n2), Space Complexity: O(m).

#### Key Points: 
1) Sort the array if necessary; 

2) Use hash map to store the value examined; 

3) Set two pointers - one at the start and the other at the end 


***
### In-place Removal Problems
[Problem 26 Remove Duplicates From Sorted Array]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/array/Problem26_RemoveDuplicatesFromSortedArray.java)

Algorithm: Use two points - One is to store the end of the result and starts from the first element; The other is to simply traverse the array and starts from the second element. If two values are different, move first pointer one step forward and change its value to the value of the second pointer.

[Problem 80 Remove Duplicates From Sorted Array 2]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/array/Problem80_RemoveDuplicatesFromSortedArray2.java)

Algorithm: Use two points - One is to store the end of the result and starts from the second element ; The other is to simply traverse the array and starts from the third element. If the value of the element prior to the first pointer and of the second pointer are different, move the first pointer one step forward and change its value to the value of the second pointer.


[Problem 27 Remove Element]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/array/Problem27_RemoveElement.java)

Algorithm: Use two points - One is to store the end of the result and starts from the first element; The other is to simply traverse the array and starts from the first element. If specified value and the value of the second pointer are different, change the value of the first pointer to the second pointer and move the first pointer one step forward.


#### Key Points: 

1) Traverse the array once - Time Complexity (n); 

2) Set two pointers - use the second pointer's value to replace the first pointer's value


***
### Search Position Problems
[Problem 33 Search in Rotate Sorted Array]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/array/Problem33_SearchInRotatedSortedArray.java)

[Problem 81 Search in Rotate Sorted Array 2]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/array/Problem81_SearchInRotateSortedArray2.java)

[Problem 34 Search for A Range]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/array/Problem34_SearchForARange.java)

[Problem 35 Search Insert Position]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/array/Problem35_SearchInsertPosition.java)

#### Key Points: 

1) Follow binary search approach; 

2) Need to pay special attention to edge cases and duplicates 


***
### Combination/Permutation Problems
[Problem 39 Combination Sum]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/array/Problem39_CombinationSum.java)

[Problem 40 Combination Sum 2]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/array/Problem40_CombinationSum2.java)

[Problem 46 Permutation](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/array/Problem46_Permutation.java)

[Problem 47 Permutation 2](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/array/Problem47_Permutation2.java)

[Problem 77 Combinations](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/array/Problem77_Combinations.java)

[Problem 78 Subsets](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/array/Problem78_Subsets.java)


[Problem 90 Subsets 2](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/array/Problem90_Subsets2.java)


#### Key Points: 

Use recursion to implement backtracking
