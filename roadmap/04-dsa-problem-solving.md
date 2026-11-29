[← OOP, SOLID & CS Fundamentals](03-oop-solid-cs-fundamentals.md) · [← Roadmap index](README.md) · [Node.js Internals →](05-node-js-internals.md)

# 4. DSA & Problem Solving

*Phase 1 · Foundations · Topic 4 of 23  ·  **Priority:** Must know*

> **About:** Almost every SDE-1 process has 1–2 coding rounds. At your level it's LeetCode Easy/Medium. Learn patterns, not 500 problems.  
> **Focus:** Arrays, strings, hashmap · Two pointers, sliding window · Stack, queue, linked list · Trees, BFS/DFS · Binary search, sorting, Big-O

### 4.1 How do you approach a coding problem in an interview?

Repeat the problem and confirm inputs, outputs and edge cases. Give a brute-force idea with its complexity. Improve it, often with a hashmap, two pointers or sorting. Explain before coding, code cleanly, then dry-run with an example and edge cases. Talk the whole time.

> [!TIP]
> Interviewers grade communication as much as the final code.

### 4.2 What is Big-O? Give common examples.

Big-O describes how time or memory grows with input size. O(1) hashmap lookup, O(log n) binary search, O(n) one loop, O(n log n) good sorting, O(n²) nested loops. We care about the worst case and drop constants.

### 4.3 Two Sum: find two numbers that add to a target.

Brute force checks every pair, O(n²). Better: walk the array once with a hashmap of value to index. For each number, check if target minus number is already in the map. That's O(n) time and O(n) space.

### 4.4 When do you use the sliding window pattern?

For problems about a contiguous subarray or substring, like longest substring without repeating characters or max sum of size k. Expand the right edge, shrink the left when a condition breaks, and track the best answer. It turns O(n²) into O(n). Rate limiters use the same idea over time.

### 4.5 When do you use two pointers?

On sorted arrays or when comparing from both ends: pair sum in a sorted array, removing duplicates, reversing, checking a palindrome, or container with most water. One pointer at each end, move based on a comparison. O(n) time, O(1) space.

### 4.6 How do you check if parentheses are valid?

Use a stack. Push opening brackets. On a closing bracket, check the top of the stack is the matching opener and pop it; otherwise it's invalid. At the end the stack must be empty. O(n).

### 4.7 How do you reverse a linked list?

Keep three pointers: prev = null, curr = head. Loop: save next, point curr.next to prev, move prev to curr, move curr to next. When curr is null, prev is the new head. O(n) time, O(1) space.

### 4.8 How do you detect a cycle in a linked list?

Floyd's algorithm: a slow pointer moves one step, a fast pointer moves two. If they ever meet, there's a cycle. If fast reaches null, there isn't. O(n) time, O(1) space.

### 4.9 Explain binary search and its common bug.

On a sorted array, check the middle; if the target is smaller go left, else go right. O(log n). Common bugs are wrong loop conditions (lo <= hi vs lo < hi) and off-by-one updates. It also works on 'answer space' problems, like the minimum capacity that satisfies a condition.

### 4.10 BFS vs DFS?

BFS uses a queue and explores level by level, so it finds the shortest path in unweighted graphs. DFS uses recursion or a stack and goes deep first, useful for paths, connected components and cycle detection. Both are O(V + E).

### 4.11 How do you find the max depth of a binary tree?

Recursively: if the node is null return 0, otherwise return 1 + max(depth(left), depth(right)). Or iteratively with BFS, counting levels. O(n).

### 4.12 What are the three DFS tree traversals?

Preorder: node, left, right. Inorder: left, node, right; on a binary search tree, it gives sorted order. Postorder: left, right, node; useful for deleting or computing from children up.

### 4.13 How do you find the first non-repeating character in a string?

Pass one: count characters in a hashmap. Pass two: return the first character with count 1. O(n) time.

### 4.14 How do you group anagrams?

For each word, build a key, either the sorted letters or a 26-letter count. Use a hashmap from key to list of words. Return the map's values.

### 4.15 What is a heap and when do you use it?

A heap is a tree-based structure where the smallest (min-heap) or largest (max-heap) item is always on top, with O(log n) insert and remove. Use it for top-K elements, merging K sorted lists or scheduling by priority.

### 4.16 Merge two sorted arrays or lists.

Use two pointers, one per input. Compare the current items, take the smaller one, and advance that pointer. When one runs out, append the rest of the other. O(n + m).

### 4.17 What is dynamic programming in simple words?

Solving a problem by breaking it into overlapping subproblems and saving their answers so you don't recompute them. Start with recursion, add memoization, then convert to a table if needed. Classic examples: climbing stairs, coin change, longest common subsequence.

### 4.18 Which sorting algorithms should you know?

Merge sort: O(n log n), stable, uses extra memory. Quick sort: O(n log n) average, O(n²) worst, in place. JavaScript's Array.sort is a stable TimSort; remember it sorts as strings by default, so pass (a, b) => a - b for numbers.

### 4.19 How would you implement an LRU cache?

Use a hashmap for O(1) lookup plus a doubly linked list to track recency. On get, move the item to the front. On put, add to the front and evict from the back when over capacity. In JavaScript, a Map keeps insertion order, so you can delete and re-set a key to mark it recent and evict map.keys().next().

> [!TIP]
> Connect it to your Redis work: Redis can use LRU eviction policies like allkeys-lru.

### 4.20 How do you find duplicates in an array?

Use a Set: loop through, and if the item is already in the set it's a duplicate; otherwise add it. O(n) time and space. If the array can be sorted, sort first and compare neighbours for O(1) extra space.

---

[← OOP, SOLID & CS Fundamentals](03-oop-solid-cs-fundamentals.md) · [← Roadmap index](README.md) · [Node.js Internals →](05-node-js-internals.md)
