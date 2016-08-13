14 problems in total

[Problem 72 Edit Distance]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/dp/Problem72_EditDistance.java)

This is a classical Dynamic Programming problem. The detail about the algorithm can be found in the book "Algorithms" Chapter 6.3 (by S. Dasgupta, C.H. Papadimitriou, and U.V. Vazirani).

##### Key Points: 

1) The key for DP is to find a way to decompose the problem so that we can write out a formula to expresses it in subproblems. This may require some experimentation.

2) Fill out a table of solution with a bottom-up manner. (Iteratively)

3) No recursion! The complexity will be extremely bad and usually exponential time! Because DP is to reduce the problem only slightly smaller (Divide-and-conquer can make the problem substantially smaller). Also, in a recursive implementation, DP will try to solve the same subproblems repeatedly.

[Problem 5 Longest Palindromic String]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/dp/Problem5_LongestPalindromicString.java)

### Path Related Problems
[Problem 64 Minimum Path Sum]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/dp/Problem64_MinimumPathSum.java)

[Problem 62 Unique Paths]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/dp/Problem62_UniquePaths.java)

[Problem 63 Unique Paths 2]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/dp/Problem63_UniquePaths2.java)


### Sum Related Problems
[Problem 53 Maximum Subarray]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/dp/Problem53_MaximumSubarray.java)

[Problem 303 Range Sum Query Immutable]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/dpdq/Problem303_RangeSumQueryImmutable.java)

##### Key Points:
1. Using DP to create sums (from 0 to index) and cache the sums into an array
2. To get result: sums[j] - sums[i] 

[Problem 304 Range Sum Query 2D Immutable]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/dp/Problem304_RangeSumQuery2DImmutable.java)

##### Key Points:
1. Using DP to create sums (from 0 to index) and cache the sums into a 2D array
2. To get result: sums(ABCD) = sums(OD) - sums(OB) - sums(OC) + sums(OA)


### Stair Problems (One step or two steps)
[Problem 70 Climbing Stairs]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/dp/Problem70_ClimbingStairs.java)

[Problem 91 Decode Ways]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/dp/Problem91_DecodeWays.java)

### Other Problems
[Problem 198 House Robber](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/dp/Problem198_HouseRobber.java)

[Problem 213 House Robber 2](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/dp/Problem213_HouseRobber2.java)

[Problem 121 Best Time To Buy And Sell Stock](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/dp/Problem121_BestTimeToBuyAndSellStock.java)

[Problem 122 Best Time To Buy And Sell Stock 2](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/dp/Problem122_BestTimeToBuyAndSellStock2.java)

[Problem 139 Word Break](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/dp/Problem121_BestTimeToBuyAndSellStock.java)

[Problem 140 Word Break 2](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/dp/Problem122_BestTimeToBuyAndSellStock2.java)

[Problem 102 Triangle]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/dp/Problem120_Triangle.java)