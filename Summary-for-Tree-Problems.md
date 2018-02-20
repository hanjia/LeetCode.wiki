34 problems in total
## Depth First Search

### In-Order Traversal
[Problem 94 Binary Tree Inorder Traversal]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/tree/Problem94_BinaryTreeInOrderTraversal.java)

[Problem 230 Kth Smallest Element In BST](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/tree/Problem230_KthSmallestElementInBST.java)

#### Key Point:
Use a stack to store parent nodes


### Pre-Order Traversal
[Problem 144 Binary Tree Preorder Traversal](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/tree/Problem144_BinaryTreePreorderTraversal.java)

[Problem 297 Serialize And Deserialize Binary Tree](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/tree/Problem297_SerializeAndDeserializeBinaryTree.java)

[Problem 114 Flatten Binary Tree To Linked List](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/tree/Problem114_FlattenBinaryTreeToLinkedList.java)

## Breadth First Search
[Problem 102 Binary Tree Level Order Traversal](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/tree/Problem102_BinaryTreeLevelOrderTraversal.java)

[Problem 107 Binary Tree Level Order Traversal 2](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/tree/Problem107_BinaryTreeLevelOrderTraversal2.java)

[Problem 103 Binary Tree Zigzag Level Order Traversal](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/tree/Problem103_BinaryTreeZigzagLevelOrderTraversal.java)

[Problem 314 Binary Tree Vertical Order Traversal](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/tree/Problem314_BinaryTreeVerticalOrderTraversal.java) Use a hashmap to store vertical column values

[Problem 98 Validate Binary Search Tree]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/tree/Problem98_ValidateBinarySearchTree.java) Could be solved by using in-order traversal as well

#### Key Points:
Use a queue to store previous nodes

## Traversal (backtracking) through recursion

* Comparison

[Problem 100 Same Tree]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/tree/Problem100_SameTree.java)

[Problem 101 Symmetric Tree]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/tree/Problem101_SymmetricTree.java)


* Depth

[Problem 104 Maximum Depth of Binary Tree](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/tree/Problem104_MaximumDepthOfBinaryTree.java)

[Problem 111 Minimum Depth Of Binary Tree](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/tree/Problem111_MinimumDepthOfBinaryTree.java)

[Problem 110 Balanced Binary Tree](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/tree/Problem110_BalancedBinaryTree.java)


* Combination

[Problem 112 Path Sum](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/tree/Problem112_PathSum.java)

[Problem 113 Path Sum 2](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/tree/Problem113_PathSum2.java)

[Problem 257 Binary Tree Paths](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/tree/Problem257_BinaryTreePaths.java)

[Problem 298 Binary Tree Longest Consecutive Sequence](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/tree/Problem298_BinaryTreeLongestConsecutiveSequence.java)




## Tree Conversion/Construction

[Problem 226 Invert Binary Tree](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/tree/Problem226_InvertBinaryTree.java)

[Problem156 Binary Tree Upside Down](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/tree/Problem156_BinaryTreeUpsideDown.java)


[Problem 108 Convert Sorted Array Into Binary Search Tree](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/tree/Problem108_ConvertSortedArrayIntoBinarySearchTree.java)

#### Key Points:
1. Find the root node first then left and right subtrees
2. Pre-order or Top-down

[Problem 109 Convert Sorted List Into Binary Search Tree](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/tree/Problem109_ConverSortedListIntoBinarySearchTree.java)

#### Key Points:
1. Need to traverse the linked list first to determine the size
2. In-order or Bottom-up

[Problem 105 Construct Binary Tree From Preorder And Inorder Traversal](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/tree/Problem105_ConstructBinaryTreeFromPreorderAndInorderTraversal.java)

[Problem 106 Construct Binary Tree From Inorder And Postorder Traversal](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/tree/Problem106_ConstructBinaryTreeFromInorderAndPostorderTraversal.java)

#### Key Points:
1. Use pre- or post-order to determine the root node
2. Use in-order to determine size of the left and right subtree 
3. Recursion

[Problem 96 Unique Binary Search Trees](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/tree/Problem96_UniqueBinarySearchTrees.java) DP solution to get a quicker result as only a count is needed. Find patterns!!

[Problem 95 Unique Binary Search Trees 2](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/tree/Problem95_UniqueBinarySearchTrees2.java) Backtracking to exhaust all possible solutions


## Lowest Common Ancestor
[Problem 236 Lowest Common Ancestor Of A Binary Tree](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/tree/Problem236_LowestCommonAncestorOfABinaryTree.java)

[Problem 235 Lowest Common Ancestor Of A Binary Search Tree](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/tree/Problem235_LowestCommonAncestorOfABinarySearchTree.java) Because of BST's nature, just need to compare two given nodes to a parent node.

#### Key Points:
Use recursion



## Special Trees
[Problem 208 Implement Trie](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/tree/Problem208_ImplementTrie.java)





[Problem 230 Kth Smallest Element In BST](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/tree/Problem230_KthSmallestElementInBST.java)


[Problem 212 Word Search 2](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/tree/Problem212_WordSearch2.java)

[Problem 347 Top K Frequent Elements](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/tree/Problem347_TopKFrequentElements.java)
Heap

[Problem 116 Populating Next Right Pointers In Each Node](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/tree/Problem116_PopulatingNextRightPointersInEachNode.java)

