23 problems in total

## Hash Table
[Problem 3 Find Longest Sub String]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/string/Problem3_LongestSubstring.java)

Algorithm: Create an array of integer with size as 256. The index is an ascii code for the character, and the value is the location of the most recent occurrence of the character. Use two pointers: start and end. The start pointer will be used to track the start of the substring. The end pointer will keep moving forward to the end of the string.

Time Complexity: O(n), Space Complexity: 1.

[Problem 242 Valid Anagram]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/string/Problem242_ValidAnagram.java)

Algorithm: Create an array of integer with size as 26 because the string contains only lowercase alphabets. The index is the order of the alphabet in alphabet list. The value is a counter for the alphabet). Traverse the two strings at the same time, and always increment the counter for the character in the first string while decrement the counter for the character in the second string.

Time Complexity: O(n), Space Complexity: 1.

[Problem 30 Substring With Concatenation Of All Words]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/string/Problem30_SubstringWithConcatenationOfAllWords.java)

Algorithm: Create a Hash map to store the frequency of each word by traversing the input array of words. Need to pay special attention to two cases: duplicates of a matching word ("foofoofoobar"); multiple results in a row ("foobarfoobar")

Time Complexity: O(n ^ 2 /m), Space Complexity: O(m * n).


[Problem 30 Substring With Concatenation Of All Words]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/string/Problem30_SubstringWithConcatenationOfAllWords.java)


[Problem 288 Unique Word Abbreviation](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/string/Problem288_UniqueWordAbbreviation.java)



## Number-String Conversion
[Problem 8 String to Integer (atoi)]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/string/Problem8_StringToInteger.java)

Algorithm: Multiply the previous result with 10 and plus the current digit. Repeat the calculation from the beginning of the string to the end. Two things to pay attention: 1) Check positive or negative; 2) Use double to store the result, and check whether the result is out of range. 

Time Complexity: O(n), Space Complexity: 1.

[Problem 12 Integer to Roman]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/string/Problem12_IntegerToRoman.java)

Algorithm:

Time Complexity:

[Problem 13 Roman to Integer]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/string/Problem13_RomanToInteger.java)

Algorithm:

Time Complexity:

## Parentheses Problems
[Problem 20 Valid Parentheses]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/string/Problem20_ValidParentheses.java)

##### Key Points:
1. Traverse the array and use a stack to store all the opening parentheses (e.g."(", "{", "[") encountered. 
2. Every time find a closing parenthesis, we pop up the top element from the stack to check whether it is the corresponding opening parenthesis
3. Time Complexity: O(n), Space Complexity: O(n)



[Problem 22 Generate Parentheses]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/string/Problem22_GenerateParentheses.java)

##### Key Points:
1. Use recursion to implement backtracking. 
2. Two base cases: number of opening parentheses is smaller than closing parentheses; both opening and closing parentheses are exhausted.
3. Time Complexity: O(n! / [(n-k)!k!] * k^2): Space Complexity: O(1)



## Palindrome Problems
[Problem 9 Palindrome Number]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/string/Problem9_PalindromeNumber.java)

[Problem 135 Valid Palindrome]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/string/Problem135_ValidPalindrome.java)

##### Key Points:
1. Simply reverse the string, and compare the result with the original string
2. Time Complexity: O(n): Space Complexity: O(n)


[Problem 214 Shortest Palindrome](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/string/Problem214_ShortestPalindrome.java)

##### Key Points:
1. An important restriction: only adding characters in front 
2. Recursively make the substring palindromic
3. Attach prefix (reversed) and suffix (original)

[Problem 5 Longest Palindrome] (https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/dpdq/Problem5_LongestPalindromicString.java) Included in DP section.

## Backtracking
[Problem 93 Restore IP Addresses](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/string/Problem93_RestoreIPAddresses.java)

[Problem 17 Letter Combinations Of A Phone Number]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/string/Problem17_LetterCombinationsOfAPhoneNumber.java)



## Other Problems
[Problem 14 Longest Common Prefix]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/string/Problem14_LongestCommonPrefix.java)

[Problem 28 Implement StrStr]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/string/Problem28_ImplementStrStr.java)

[Problem 179 Largest Number]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/string/Problem179_LargestNumber.java)

##### Key Points:
Need to use a comparator to sort the array: (s1 + s2) VS. (s2 + s1)


[Problem 38 Count And Say]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/string/Problem38_CountAndSay.java)

[Problem 49 Group Anagrams]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/string/Problem49_GroupAnagrams.java)

##### Key Points:
First group and store in a map. Then sort the strings in a group.

[Problem 10 Regular Expression Matching](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/string/Problem10_RegularExpressionMatching.java)

##### Key Points:
Need to evaluate different conditions based on the pattern's characteristics, such as length, first character, and second character.

[Problem 161 One Edit Distance](https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/string/Problem161_OneEditDistance.java)

##### Key Points:
The distance can be attributed to 1) modification; 2) deletion

[Problem 6 ZigZag]
(https://github.com/hanjia/LeetCode/blob/master/src/main/java/org/hanjia/leetcode/string/Problem6_ZigZag.java)

##### Key Points:
1. ZigZag size (A -> F will be one ZigZag) will be (2 * nRows - 2). 
2. The first and last row element will be easy: Iterate all the elements and print the elements at (rowNumber + zigzagSize). 
3. Rows between first and last rows: Besides elements at (rowNumber + zigzagSize). 
4. We also need to fetch elements at rowNumber + zigzagSize * 2 - rowNumber * 2