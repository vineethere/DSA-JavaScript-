# DSA in JavaScript

**63 problems** solved in JavaScript from LeetCode, NeetCode 250 and GeeksforGeeks, practised from June 2025 to now.

The solutions are grouped by pattern. Many files keep more than one approach, usually brute force first and then the optimised version, with notes on time and space complexity. The files are study notes, so a file may hold several versions of the same `Solution` class.

## Topics

| Pattern | Problems |
|---|---|
| [Arrays & Hashing](#arrays--hashing) | 18 |
| [Two Pointers](#two-pointers) | 9 |
| [Sliding Window](#sliding-window) | 5 |
| [Stack & Queue (incl. monotonic stack)](#stack--queue-incl-monotonic-stack) | 9 |
| [Binary Search (incl. binary search on answer)](#binary-search-incl-binary-search-on-answer) | 4 |
| [Linked List](#linked-list) | 5 |
| [Trees](#trees) | 3 |
| [Trie](#trie) | 1 |
| [Heap / Priority Queue](#heap--priority-queue) | 2 |
| [Graphs](#graphs) | 3 |
| [Backtracking](#backtracking) | 3 |
| [Intervals](#intervals) | 1 |
| **Total** | **63** |

Data structures implemented from scratch: **Min Heap**, **Trie**, **HashMap**, **HashSet**, **Stack using Queues**, **Queue using Stacks**, **Min Stack**, **Queue using Array**.

## Arrays & Hashing

| Problem | Solution | Source | Solved |
|---|---|---|---|
| Concatenation of Array | [concatenation-of-array.js](01-arrays-and-hashing/concatenation-of-array.js) | [NeetCode](https://neetcode.io/problems/concatenation-of-array?list=neetcode250) | 2025-06-17 |
| Contains Duplicate | [contains-duplicate.js](01-arrays-and-hashing/contains-duplicate.js) | [NeetCode](https://neetcode.io/problems/duplicate-integer?list=neetcode250) | 2025-06-18 |
| Valid Anagram | [valid-anagram.js](01-arrays-and-hashing/valid-anagram.js) | [NeetCode](https://neetcode.io/problems/is-anagram?list=neetcode250) | 2025-06-18 |
| Two Sum | [two-sum.js](01-arrays-and-hashing/two-sum.js) | [NeetCode](https://neetcode.io/problems/two-integer-sum?list=neetcode250) | 2025-06-19 |
| Group Anagrams | [group-anagrams.js](01-arrays-and-hashing/group-anagrams.js) | [NeetCode](https://neetcode.io/problems/anagram-groups?list=neetcode250) | 2025-06-23 |
| Longest Common Prefix | [longest-common-prefix.js](01-arrays-and-hashing/longest-common-prefix.js) | [NeetCode](https://neetcode.io/problems/longest-common-prefix?list=neetcode250) | 2025-06-21 |
| Remove Element | [remove-element.js](01-arrays-and-hashing/remove-element.js) | [NeetCode](https://neetcode.io/problems/remove-element?list=neetcode250) | 2025-06-22 |
| Majority Element | [majority-element.js](01-arrays-and-hashing/majority-element.js) | [NeetCode](https://neetcode.io/problems/majority-element?list=neetcode250) | 2025-06-24 |
| Design HashSet | [design-hashset.js](01-arrays-and-hashing/design-hashset.js) | [NeetCode](https://neetcode.io/problems/design-hashset?list=neetcode250) | 2025-06-25 |
| Design HashMap | [design-hashmap.js](01-arrays-and-hashing/design-hashmap.js) | [NeetCode](https://neetcode.io/problems/design-hashmap?list=neetcode250) | 2025-06-25 |
| Sort an Array | [sort-an-array.js](01-arrays-and-hashing/sort-an-array.js) | [NeetCode](https://neetcode.io/problems/sort-an-array?list=neetcode250) | 2025-07-05 |
| Sort Colors | [sort-colors.js](01-arrays-and-hashing/sort-colors.js) | [NeetCode](https://neetcode.io/problems/sort-colors?list=neetcode250) | 2025-07-12 |
| Top K Frequent Elements | [top-k-frequent-elements.js](01-arrays-and-hashing/top-k-frequent-elements.js) | [NeetCode](https://neetcode.io/problems/top-k-elements-in-list?list=neetcode250) | 2025-07-28 |
| Encode and Decode Strings | [encode-and-decode-strings.js](01-arrays-and-hashing/encode-and-decode-strings.js) | [NeetCode](https://neetcode.io/problems/string-encode-and-decode?list=neetcode250) | 2025-07-29 |
| Product of Array Except Self | [product-of-array-except-self.js](01-arrays-and-hashing/product-of-array-except-self.js) | [NeetCode](https://neetcode.io/problems/products-of-array-discluding-self?list=neetcode150) | 2025-07-04 |
| Longest Consecutive Sequence | [longest-consecutive-sequence.js](01-arrays-and-hashing/longest-consecutive-sequence.js) | [NeetCode](https://neetcode.io/problems/longest-consecutive-sequence?list=neetcode250) | 2025-07-11 |
| Segregate 0s and 1s | [segregate-0s-and-1s.js](01-arrays-and-hashing/segregate-0s-and-1s.js) | [GeeksforGeeks](https://www.geeksforgeeks.org/dsa/segregate-0s-and-1s-in-an-array-by-traversing-array-once/) | 2025-06-22 |
| Rotate Array | [rotate-array.js](01-arrays-and-hashing/rotate-array.js) | [NeetCode](https://neetcode.io/problems/rotate-array?list=neetcode250) | 2025-07-31 |

## Two Pointers

| Problem | Solution | Source | Solved |
|---|---|---|---|
| Valid Palindrome | [valid-palindrome.js](02-two-pointers/valid-palindrome.js) | [NeetCode](https://neetcode.io/problems/is-palindrome?list=neetcode250) | 2025-06-26 |
| Valid Palindrome II | [valid-palindrome-ii.js](02-two-pointers/valid-palindrome-ii.js) | [NeetCode](https://neetcode.io/problems/valid-palindrome-ii?list=neetcode250) | 2025-06-30 |
| Two Sum II (Sorted Input) | [two-sum-ii-sorted-input.js](02-two-pointers/two-sum-ii-sorted-input.js) | [NeetCode](https://neetcode.io/problems/two-integer-sum-ii?list=neetcode250) | 2025-06-26 |
| 3Sum | [3sum.js](02-two-pointers/3sum.js) | [NeetCode](https://neetcode.io/problems/three-integer-sum?list=neetcode250) | 2025-07-26 |
| 4Sum | [4sum.js](02-two-pointers/4sum.js) | [NeetCode](https://neetcode.io/problems/4sum?list=neetcode250) | 2025-07-30 |
| Container With Most Water | [container-with-most-water.js](02-two-pointers/container-with-most-water.js) | [LeetCode](https://leetcode.com/problems/container-with-most-water/) | 2026-09-26 |
| Merge Sorted Array | [merge-sorted-array.js](02-two-pointers/merge-sorted-array.js) | [NeetCode](https://neetcode.io/problems/merge-sorted-array?list=neetcode250) | 2025-06-29 |
| Merge Strings Alternately | [merge-strings-alternately.js](02-two-pointers/merge-strings-alternately.js) | [NeetCode](https://neetcode.io/problems/merge-strings-alternately?list=neetcode250) | 2025-06-30 |
| Remove Duplicates From Sorted Array | [remove-duplicates-from-sorted-array.js](02-two-pointers/remove-duplicates-from-sorted-array.js) | [NeetCode](https://neetcode.io/problems/remove-duplicates-from-sorted-array?list=neetcode250) | 2025-06-29 |

## Sliding Window

| Problem | Solution | Source | Solved |
|---|---|---|---|
| Best Time to Buy and Sell Stock | [best-time-to-buy-and-sell-stock.js](03-sliding-window/best-time-to-buy-and-sell-stock.js) | [NeetCode](https://neetcode.io/problems/buy-and-sell-crypto?list=neetcode250) | 2025-08-04 |
| Contains Duplicate II | [contains-duplicate-ii.js](03-sliding-window/contains-duplicate-ii.js) | [NeetCode](https://neetcode.io/problems/contains-duplicate-ii?list=neetcode250) | 2025-08-01 |
| Max Sum Subarray of size K | [max-sum-subarray-of-size-k.js](03-sliding-window/max-sum-subarray-of-size-k.js) | [GeeksforGeeks](https://www.geeksforgeeks.org/problems/max-sum-subarray-of-size-k5313/1) | 2026-09-18 |
| Longest Substring Without Repeating Characters | [longest-substring-without-repeating-characters.js](03-sliding-window/longest-substring-without-repeating-characters.js) | [LeetCode](https://leetcode.com/problems/longest-substring-without-repeating-characters/) | 2026-09-21 |
| Sliding Window Maximum | [sliding-window-maximum.js](03-sliding-window/sliding-window-maximum.js) | [LeetCode](https://leetcode.com/problems/sliding-window-maximum/) | 2026-09-27 |

## Stack & Queue (incl. monotonic stack)

| Problem | Solution | Source | Solved |
|---|---|---|---|
| Baseball Game | [baseball-game.js](04-stack-and-queue/baseball-game.js) | [NeetCode](https://neetcode.io/problems/baseball-game?list=neetcode250) | 2025-07-01 |
| Valid Parentheses | [valid-parentheses.js](04-stack-and-queue/valid-parentheses.js) | [NeetCode](https://neetcode.io/problems/validate-parentheses?list=neetcode250) | 2025-07-01 |
| Implement Stack Using Queues | [implement-stack-using-queues.js](04-stack-and-queue/implement-stack-using-queues.js) | [NeetCode](https://neetcode.io/problems/implement-stack-using-queues?list=neetcode250) | 2025-07-02 |
| Implement Queue using Stacks | [implement-queue-using-stacks.js](04-stack-and-queue/implement-queue-using-stacks.js) | [NeetCode](https://neetcode.io/problems/implement-queue-using-stacks?list=neetcode250) | 2025-07-03 |
| Min Stack | [min-stack.js](04-stack-and-queue/min-stack.js) | [NeetCode](https://neetcode.io/problems/minimum-stack?list=neetcode250) | 2025-07-04 |
| Evaluate Reverse Polish Notation | [evaluate-reverse-polish-notation.js](04-stack-and-queue/evaluate-reverse-polish-notation.js) | [NeetCode](https://neetcode.io/problems/evaluate-reverse-polish-notation?list=neetcode250) | 2025-07-06 |
| Daily Temperatures | [daily-temperatures.js](04-stack-and-queue/daily-temperatures.js) | [LeetCode](https://leetcode.com/problems/daily-temperatures/) | 2026-09-21 |
| Next Greater in Circular Array | [next-greater-in-circular-array.js](04-stack-and-queue/next-greater-in-circular-array.js) | [GeeksforGeeks](https://www.geeksforgeeks.org/problems/next-greater-element/1) | 2026-09-23 |
| Queue Using Array | [queue-using-array.js](04-stack-and-queue/queue-using-array.js) | [GeeksforGeeks](https://www.geeksforgeeks.org/problems/implement-queue-using-array/1) | 2026-09-24 |

## Binary Search (incl. binary search on answer)

| Problem | Solution | Source | Solved |
|---|---|---|---|
| Search in Rotated Sorted Array | [search-in-rotated-sorted-array.js](05-binary-search/search-in-rotated-sorted-array.js) | [LeetCode](https://leetcode.com/problems/search-in-rotated-sorted-array/description/) | 2026-10-12 |
| Koko Eating Bananas | [koko-eating-bananas.js](05-binary-search/koko-eating-bananas.js) | [LeetCode](https://leetcode.com/problems/koko-eating-bananas/) | 2026-10-19 |
| Capacity To Ship Packages Within D Days | [capacity-to-ship-packages-within-d-days.js](05-binary-search/capacity-to-ship-packages-within-d-days.js) | [LeetCode](https://leetcode.com/problems/capacity-to-ship-packages-within-d-days/) | 2026-10-20 |
| Count Number of Rectangles Containing Each Point | [count-number-of-rectangles-containing-each-point.js](05-binary-search/count-number-of-rectangles-containing-each-point.js) | [LeetCode](https://leetcode.com/problems/count-number-of-rectangles-containing-each-point/) | 2026-11-18 |

## Linked List

| Problem | Solution | Source | Solved |
|---|---|---|---|
| Reverse Linked List | [reverse-linked-list.js](06-linked-list/reverse-linked-list.js) | [LeetCode](https://leetcode.com/problems/reverse-linked-list/) | 2026-09-22 |
| Merge Two Sorted Lists | [merge-two-sorted-lists.js](06-linked-list/merge-two-sorted-lists.js) | [LeetCode](https://leetcode.com/problems/merge-two-sorted-lists/description/) | 2026-10-06 |
| Detect Loop in Linked List | [detect-loop-in-linked-list.js](06-linked-list/detect-loop-in-linked-list.js) | [GeeksforGeeks](https://www.geeksforgeeks.org/problems/detect-loop-in-linked-list/1) | 2026-09-25 |
| Middle of Linked List | [middle-of-linked-list.js](06-linked-list/middle-of-linked-list.js) | [GeeksforGeeks](https://www.geeksforgeeks.org/problems/finding-middle-element-in-a-linked-list/1) | 2026-09-25 |
| Kth Node from End of Linked List | [kth-node-from-end-of-linked-list.js](06-linked-list/kth-node-from-end-of-linked-list.js) | [GeeksforGeeks](https://www.geeksforgeeks.org/problems/nth-node-from-end-of-linked-list/1) | 2026-09-23 |

## Trees

| Problem | Solution | Source | Solved |
|---|---|---|---|
| Validate Binary Search Tree | [validate-binary-search-tree.js](07-trees/validate-binary-search-tree.js) | [LeetCode](https://leetcode.com/problems/validate-binary-search-tree/) | 2026-10-06 |
| Lowest Common Ancestor of a Binary Tree | [lowest-common-ancestor-of-a-binary-tree.js](07-trees/lowest-common-ancestor-of-a-binary-tree.js) | [LeetCode](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/) | 2026-10-06 |
| Right View of a Binary Tree | [right-view-of-a-binary-tree.js](07-trees/right-view-of-a-binary-tree.js) | [GeeksforGeeks](https://www.geeksforgeeks.org/problems/right-view-of-binary-tree/1) | 2026-09-25 |

## Trie

| Problem | Solution | Source | Solved |
|---|---|---|---|
| Implement Trie (Prefix Tree) | [implement-trie-prefix-tree.js](08-trie/implement-trie-prefix-tree.js) | [LeetCode](https://leetcode.com/problems/implement-trie-prefix-tree/description/) | 2026-10-12 |

## Heap / Priority Queue

| Problem | Solution | Source | Solved |
|---|---|---|---|
| Min Heap Implementation | [min-heap-implementation.js](09-heap/min-heap-implementation.js) | [GeeksforGeeks](https://www.geeksforgeeks.org/problems/min-heap-implementation/1) | 2026-10-17 |
| Kth Largest Element in an Array | [kth-largest-element-in-an-array.js](09-heap/kth-largest-element-in-an-array.js) | [LeetCode](https://leetcode.com/problems/kth-largest-element-in-an-array/) | 2026-10-20 |

## Graphs

| Problem | Solution | Source | Solved |
|---|---|---|---|
| BFS of Graph | [bfs-of-graph.js](10-graphs/bfs-of-graph.js) | [GeeksforGeeks](https://www.geeksforgeeks.org/problems/bfs-traversal-of-graph/1) | 2026-10-20 |
| DFS of Graph | [dfs-of-graph.js](10-graphs/dfs-of-graph.js) | [GeeksforGeeks](https://www.geeksforgeeks.org/problems/depth-first-traversal-for-a-graph/1) | 2026-10-20 |
| Number of Islands | [number-of-islands.js](10-graphs/number-of-islands.js) | [LeetCode](https://leetcode.com/problems/number-of-islands/) | 2026-10-20 |

## Backtracking

| Problem | Solution | Source | Solved |
|---|---|---|---|
| Subsets | [subsets.js](11-backtracking/subsets.js) | [LeetCode](https://leetcode.com/problems/subsets/) | 2026-09-23 |
| Letter Combinations of a Phone Number | [letter-combinations-of-a-phone-number.js](11-backtracking/letter-combinations-of-a-phone-number.js) | [LeetCode](https://leetcode.com/problems/letter-combinations-of-a-phone-number/) | 2026-10-12 |
| Word Search | [word-search.js](11-backtracking/word-search.js) | [LeetCode](https://leetcode.com/problems/word-search/) | 2026-09-26 |

## Intervals

| Problem | Solution | Source | Solved |
|---|---|---|---|
| Merge Intervals | [merge-intervals.js](12-intervals/merge-intervals.js) | [LeetCode](https://leetcode.com/problems/merge-intervals/) | 2026-12-15 |
