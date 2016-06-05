17 problems in total

## Merged Sorted List Problems 
[Problem 21 Merge Two Sorted Lists]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/linkedlist/Problem21_MergeTwoSortedLists.java)

[Problem 23 Merge N Sorted Lists]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/linkedlist/Problem23_MergeNSortedLists.java)

#### Key Points:
1) Use a priority queue as sliding window

2) Start by pushing the first node of each list into queue


## Swap Node/Reverse List Problems 

[Problem 206 Reverse Linked List](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/linkedlist/Problem206_ReverseLinkedList.java)

#### Key Points:
Use three pointers: previous, current and next

[Problem 24 Swap Nodes In Pairs]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/linkedlist/Problem24_SwapNodeInPair.java)

#### Key Points:
1) Need to use a dummy node, and two pointers for reversing

[Problem 25 Reverse Nodes in K-Group]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/linkedlist/Problem25_ReverseNodesInKGroup.java)

#### Key Points:
1) Need to use a dummy node

2) In the main function, use two pointers to traverse: previous and current. When current reaches k, just reverse nodes between previous (as starting point) and current's next node (as ending point).

3) In the reverse function, another two pointers are needed: previous and current. The previous to track the last node in the group after reversal so we can return and attach it to the part afterwards. 


[Problem 92 Reverse Linked List 2](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/linkedlist/Problem92_ReverseLinkedList2.java)

#### Key Points:
Use the same reverse function as above to reverse the node between m and n

## Remove Element Problems
[Problem 19 Remove Nth Node From End Of Linked List](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/linkedlist/Problem19_RemoveNthNodeFromEndOfList.java)

#### Key Points:
1) Set two pointers: N will the distance between them

2) Move two pointers at the same, and stop util the one ahead reaches the end of the list


[Problem 203 Remove Elements From Linked List](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/linkedlist/Problem203_RemoveLinkedListElements.java)

[Problem 83 Remove Duplicates From Linked List](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/linkedlist/Problem83_RemoveDuplicatesFromSortedList.java)

[Problem 82 Remove Duplicates From Linked List 2](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/linkedlist/Problem82_RemoveDuplicatesFromSortedList2.java)

#### Key Points:
The challenge is to track the predecessor for the node at which a duplicate is firstly found. Therefore, 1) a dummy node is needed to be attached to the list; 2) we always check current node's next and next's next for duplicates instead of looking at current node itself.


## Rotate/Partition Linked List Problems

[Problem 61 Rotate Linked List](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/linkedlist/Problem61_RotateList.java)

[Problem 86 Partition Linked List](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/linkedlist/Problem86_PartitionList.java)


## Linked List With Cycle Problems
[Problem 141 Linked List Cycle](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/linkedlist/Problem141_LinkedListCycle.java)

#### Key Points:
Use two pointers：p1 moves one step a time; p2 moves two steps a time. Stop when they meet and return true.

[Problem 142 Linked List Cycle 2](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/linkedlist/Problem142_LinkedListCycle2.java)

#### Key Points:
1. Follow the same approach above
2. Trick: the location at which two points stop has the same distance to the entrance with the beginning of the list

[Problem 160 Intersection Of Two Linked Lists](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/linkedlist/Problem160_IntersectionOfTwoLinkedLists.java)

#### Key Points:
1. Get the gap n between two lists' size
2. Move the pointer for the longer list n steps ahead
3. Move two pointers at the same time until their values are equal

## Other Problems
[Problem 2 Add Two Numbers](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/linkedlist/Problem2_AddTwoNumber.java)

#### Key Points:
1. Carry-on
2. Determine whether a new digit is needed

[Problem 146 LRU Cache](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/linkedlist/Problem146_LRUCache.java)

#### Key Points
1) Data structure: HashMap and Doubly Linked List

2) Start with a head and tail node in the list. The reason to track a tail node is to easily identify the location to insert a new node O(1).