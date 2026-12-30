# NeetCode 150｜Google L4 練習進度

> 階段：**Phase 1 — NeetCode 150**。**此檔是每日出題的唯一題單與進度依據（選題 Gate），不只是統計表。**詳細解題筆記在 `problems/`，面試回訪與弱點在 [sessions.md](sessions.md)，題型掌握證據在 [coverage.md](coverage.md)。

- 題單：[NeetCode 150](https://neetcode.io/practice/practice/neetcode150)（18 個類別，150 題）。
- 建立日期：2026-12-20（Asia/Taipei）。
- 題目清單依 NeetCode 分類整理；來源為 [NeetCode 網站](https://neetcode.io/practice/practice/neetcode150)，並以 [公開題單資料](https://github.com/krmanik/Anki-NeetCode/blob/main/neetcode-150-list.json) 核對。
- **當前學習位置：Arrays & Hashing**（依 NeetCode roadmap 順序推進，必要時用已知弱點的題單內變形交錯複習）。
- **下一次選題：** 先從 Arrays & Hashing 的未驗證題中，依前置概念與近期曝光確認題目；不預先固定當天題號，以免無法處理七天去重與臨時加練。
- **每次出題前：** 讀本檔「當前學習位置 → 各題狀態」，再對照 [coverage.md](coverage.md) 的題型證據和 [sessions.md](sessions.md) 的最近七天／回訪缺口。**不得只憑 coverage 任意從題單外出題。**
- **每次結束後：** 先更新本檔當題狀態與 Verified 數，根據真實進展決定是否調整「當前學習位置」；有新增題型證據才同步 coverage；有未完成追問／弱點才同步 sessions。三份紀錄應一致。
- **目前已獨立驗證：1/150**，已完成 6 題實作（含提示）。LC 242 已獨立驗證，LC 1、49、347、36、128 經提示後 AC，仍待獨立驗證。LC 238 已暫停於推導階段。這是保守的證據基準，**不表示以前沒做過**；下方有標註 `已有筆記` 的題目即代表曾留下資料，但不直接等同 Independent。
- 請勿僅因「看過解法／使用提示後 AC／有 GitHub 筆記」就勾選完成。

## 狀態與更新規則

- `[ ] 未驗證`：未見足以判定獨立掌握的證據，可能曾經做過。
- `[ ] 已有筆記，待獨立驗證`：曾留資料或 AC 紀錄，但還缺完整的獨立實作與驗證證據。
- `[ ] In Progress`：已開始練習，還沒完成；詳細卡點寫入 `sessions.md`。
- `[ ] Guided AC`：經提示後完成正確解法，保留回訪；不算 Verified。
- `[x] Verified`：不看題解、不接受演算法提示，獨立提出演算法與正確性理由、Worst-Case Complexity，完成 C++17、測過正常和邊界並有具體紀錄。曾經解過不構成排除條件；僅有過往 AC 或筆記不能直接勾選。需在確認證據後才勾選；更新分類標題和全局計數。
- **Pattern Mastery** 另外在 [coverage.md](coverage.md) 追蹤跨題遷移與陌生變形的獨立證據；單題 Verified 不代表整個 Pattern 已掌握。
- 每日出題：優先未驗證題，按題型集中學習；同一題至少間隔完整 7 天，不為湊完成數而跳過能力驗證。
- 記錄每次狀態變更時，可加上日期與相關筆記連結；已累積的練習史不必覆寫。

## 題型總覽

| 類別 | Verified | 已有筆記、尚未獨立驗證 | 總數 |
|---|---:|---:|---:|
| Arrays & Hashing | 1 | 5 | 9 |
| Two Pointers | 0 | 0 | 5 |
| Sliding Window | 0 | 2 | 6 |
| Stack | 0 | 1 | 6 |
| Binary Search | 0 | 0 | 7 |
| Linked List | 0 | 1 | 11 |
| Trees | 0 | 0 | 15 |
| Heap / Priority Queue | 0 | 1 | 7 |
| Backtracking | 0 | 4 | 10 |
| Tries | 0 | 0 | 3 |
| Graphs | 0 | 2 | 13 |
| Advanced Graphs | 0 | 1 | 6 |
| 1-D Dynamic Programming | 0 | 3 | 12 |
| 2-D Dynamic Programming | 0 | 1 | 11 |
| Greedy | 0 | 1 | 8 |
| Intervals | 0 | 1 | 6 |
| Math & Geometry | 0 | 3 | 8 |
| Bit Manipulation | 0 | 0 | 7 |
| **Total** | **1** | **26** | **150** |

---

## Arrays & Hashing（1/9 Verified）

- [ ] [Contains Duplicate](https://neetcode.io/problems/duplicate-integer?list=neetcode150) · Easy · 未驗證
- [x] [Valid Anagram](https://neetcode.io/problems/is-anagram?list=neetcode150) · Easy · **Independent / Verified（2026-12-27，曾解過，本地測試通過，平台 AC 未確認）**；[解題筆記](../problems/frequency-counting/valid_anagram.md)；UTF-8 Follow-up（2026-12-28）Minor Hint／口述完成，未實作測試
- [ ] [Two Sum](https://neetcode.io/problems/two-integer-sum?list=neetcode150) · Easy · **Minor Hint / AC（2026-12-29）** · [解題筆記](../problems/frequency-counting/two_sum.md) · 自行設計補數表，重複鍵的正確性說明經反例釐清，待獨立驗證。另見[配對計數追問](../problems/frequency-counting/two_sum.md#follow-ups)（2026-12-30，Minor Hint，修正版通過本地測試）。
- [ ] [Group Anagrams](https://neetcode.io/problems/anagram-groups?list=neetcode150) · Medium · **Minor Hint / AC（2026-12-20）**；[解題筆記](../problems/frequency-counting/group_anagrams.md)，待逐題獨立驗證；另以變形驗證遷移能力
- [ ] [Top K Frequent Elements](https://neetcode.io/problems/top-k-elements-in-list?list=neetcode150) · Medium · **Major Hint / AC（2026-12-22）**；[解題筆記](../problems/frequency-counting/top_k_frequent_elements.md)，核心轉換待獨立驗證；另以陌生題驗證遷移能力
- [ ] [Encode and Decode Strings](https://neetcode.io/problems/string-encode-and-decode?list=neetcode150) · Medium · 未驗證
- [ ] [Product of Array Except Self](https://neetcode.io/problems/products-of-array-discluding-self?list=neetcode150) · Medium · **In Progress（2026-12-28）** · 題敘提前透露方向，推導後暫停，見[待續追問](sessions.md#待續追問)。
- [ ] [Valid Sudoku](https://neetcode.io/problems/valid-sudoku?list=neetcode150) · Medium · **Minor Hint / AC（2026-12-23）**；[解題筆記](../problems/frequency-counting/valid_sudoku.md)，曾解過，本次仍有提示，待逐題獨立驗證；動態更新 Follow-up 經引導完成，本地測試通過
- [ ] [Longest Consecutive Sequence](https://neetcode.io/problems/longest-consecutive-sequence?list=neetcode150) · Medium · **Minor Hint / AC（2026-12-25）**，[解題筆記](../problems/frequency-counting/longest_consecutive_sequence.md)，待獨立說明去重與雜湊最壞成本

## Two Pointers（0/5 Verified）

- [ ] [Valid Palindrome](https://neetcode.io/problems/is-palindrome?list=neetcode150) · Easy · 未驗證
- [ ] [Two Sum II Input Array Is Sorted](https://neetcode.io/problems/two-integer-sum-ii?list=neetcode150) · Medium · 未驗證
- [ ] [3Sum](https://neetcode.io/problems/three-integer-sum?list=neetcode150) · Medium · 未驗證
- [ ] [Container With Most Water](https://neetcode.io/problems/max-water-container?list=neetcode150) · Medium · 未驗證
- [ ] [Trapping Rain Water](https://neetcode.io/problems/trapping-rain-water?list=neetcode150) · Hard · 未驗證

## Sliding Window（0/6 Verified）

- [ ] [Best Time to Buy And Sell Stock](https://neetcode.io/problems/buy-and-sell-crypto?list=neetcode150) · Easy · 未驗證
- [ ] [Longest Substring Without Repeating Characters](https://neetcode.io/problems/longest-substring-without-duplicates?list=neetcode150) · Medium · 未驗證
- [ ] [Longest Repeating Character Replacement](https://neetcode.io/problems/longest-repeating-substring-with-replacement?list=neetcode150) · Medium · 未驗證
- [ ] [Permutation In String](https://neetcode.io/problems/permutation-string?list=neetcode150) · Medium · 未驗證
- [ ] [Minimum Window Substring](https://neetcode.io/problems/minimum-window-with-characters?list=neetcode150) · Hard · 已有筆記（[查看](../problems/sliding-window/minimum_window_substring.md)），待獨立驗證
- [ ] [Sliding Window Maximum](https://neetcode.io/problems/sliding-window-maximum?list=neetcode150) · Hard · 已有筆記（[查看](../problems/sliding-window/sliding_window_maximum.md)），待獨立驗證

## Stack（0/6 Verified）

- [ ] [Valid Parentheses](https://neetcode.io/problems/validate-parentheses?list=neetcode150) · Easy · 未驗證
- [ ] [Min Stack](https://neetcode.io/problems/minimum-stack?list=neetcode150) · Medium · 未驗證
- [ ] [Evaluate Reverse Polish Notation](https://neetcode.io/problems/evaluate-reverse-polish-notation?list=neetcode150) · Medium · 未驗證
- [ ] [Daily Temperatures](https://neetcode.io/problems/daily-temperatures?list=neetcode150) · Medium · 未驗證
- [ ] [Car Fleet](https://neetcode.io/problems/car-fleet?list=neetcode150) · Medium · 未驗證
- [ ] [Largest Rectangle In Histogram](https://neetcode.io/problems/largest-rectangle-in-histogram?list=neetcode150) · Hard · 已有筆記（[查看](../problems/monotonic-stack/largest_rectangle_in_histogram.md)），待獨立驗證

## Binary Search（0/7 Verified）

- [ ] [Binary Search](https://neetcode.io/problems/binary-search?list=neetcode150) · Easy · 未驗證
- [ ] [Search a 2D Matrix](https://neetcode.io/problems/search-2d-matrix?list=neetcode150) · Medium · 未驗證
- [ ] [Koko Eating Bananas](https://neetcode.io/problems/eating-bananas?list=neetcode150) · Medium · 未驗證
- [ ] [Find Minimum In Rotated Sorted Array](https://neetcode.io/problems/find-minimum-in-rotated-sorted-array?list=neetcode150) · Medium · 未驗證
- [ ] [Search In Rotated Sorted Array](https://neetcode.io/problems/find-target-in-rotated-sorted-array?list=neetcode150) · Medium · 未驗證
- [ ] [Time Based Key Value Store](https://neetcode.io/problems/time-based-key-value-store?list=neetcode150) · Medium · 未驗證
- [ ] [Median of Two Sorted Arrays](https://neetcode.io/problems/median-of-two-sorted-arrays?list=neetcode150) · Hard · 未驗證

## Linked List（0/11 Verified）

- [ ] [Reverse Linked List](https://neetcode.io/problems/reverse-a-linked-list?list=neetcode150) · Easy · 未驗證
- [ ] [Merge Two Sorted Lists](https://neetcode.io/problems/merge-two-sorted-linked-lists?list=neetcode150) · Easy · 未驗證
- [ ] [Linked List Cycle](https://neetcode.io/problems/linked-list-cycle-detection?list=neetcode150) · Easy · 未驗證
- [ ] [Reorder List](https://neetcode.io/problems/reorder-linked-list?list=neetcode150) · Medium · 已有筆記（[查看](../problems/linked-list/reorder_list.md)），待獨立驗證
- [ ] [Remove Nth Node From End of List](https://neetcode.io/problems/remove-node-from-end-of-linked-list?list=neetcode150) · Medium · 未驗證
- [ ] [Copy List With Random Pointer](https://neetcode.io/problems/copy-linked-list-with-random-pointer?list=neetcode150) · Medium · 未驗證
- [ ] [Add Two Numbers](https://neetcode.io/problems/add-two-numbers?list=neetcode150) · Medium · 未驗證
- [ ] [Find The Duplicate Number](https://neetcode.io/problems/find-duplicate-integer?list=neetcode150) · Medium · 未驗證
- [ ] [LRU Cache](https://neetcode.io/problems/lru-cache?list=neetcode150) · Medium · 未驗證
- [ ] [Merge K Sorted Lists](https://neetcode.io/problems/merge-k-sorted-linked-lists?list=neetcode150) · Hard · 未驗證
- [ ] [Reverse Nodes In K Group](https://neetcode.io/problems/reverse-nodes-in-k-group?list=neetcode150) · Hard · 未驗證

## Trees（0/15 Verified）

- [ ] [Invert Binary Tree](https://neetcode.io/problems/invert-a-binary-tree?list=neetcode150) · Easy · 未驗證
- [ ] [Maximum Depth of Binary Tree](https://neetcode.io/problems/depth-of-binary-tree?list=neetcode150) · Easy · 未驗證
- [ ] [Diameter of Binary Tree](https://neetcode.io/problems/binary-tree-diameter?list=neetcode150) · Easy · 未驗證
- [ ] [Balanced Binary Tree](https://neetcode.io/problems/balanced-binary-tree?list=neetcode150) · Easy · 未驗證
- [ ] [Same Tree](https://neetcode.io/problems/same-binary-tree?list=neetcode150) · Easy · 未驗證
- [ ] [Subtree of Another Tree](https://neetcode.io/problems/subtree-of-a-binary-tree?list=neetcode150) · Easy · 未驗證
- [ ] [Lowest Common Ancestor of a Binary Search Tree](https://neetcode.io/problems/lowest-common-ancestor-in-binary-search-tree?list=neetcode150) · Medium · 未驗證
- [ ] [Binary Tree Level Order Traversal](https://neetcode.io/problems/level-order-traversal-of-binary-tree?list=neetcode150) · Medium · 未驗證
- [ ] [Binary Tree Right Side View](https://neetcode.io/problems/binary-tree-right-side-view?list=neetcode150) · Medium · 未驗證
- [ ] [Count Good Nodes In Binary Tree](https://neetcode.io/problems/count-good-nodes-in-binary-tree?list=neetcode150) · Medium · 未驗證
- [ ] [Validate Binary Search Tree](https://neetcode.io/problems/valid-binary-search-tree?list=neetcode150) · Medium · 未驗證
- [ ] [Kth Smallest Element In a Bst](https://neetcode.io/problems/kth-smallest-integer-in-bst?list=neetcode150) · Medium · 未驗證
- [ ] [Construct Binary Tree From Preorder And Inorder Traversal](https://neetcode.io/problems/binary-tree-from-preorder-and-inorder-traversal?list=neetcode150) · Medium · 未驗證
- [ ] [Binary Tree Maximum Path Sum](https://neetcode.io/problems/binary-tree-maximum-path-sum?list=neetcode150) · Hard · 未驗證
- [ ] [Serialize And Deserialize Binary Tree](https://neetcode.io/problems/serialize-and-deserialize-binary-tree?list=neetcode150) · Hard · 未驗證

## Heap / Priority Queue（0/7 Verified）

- [ ] [Kth Largest Element In a Stream](https://neetcode.io/problems/kth-largest-integer-in-a-stream?list=neetcode150) · Easy · 未驗證
- [ ] [Last Stone Weight](https://neetcode.io/problems/last-stone-weight?list=neetcode150) · Easy · 未驗證
- [ ] [K Closest Points to Origin](https://neetcode.io/problems/k-closest-points-to-origin?list=neetcode150) · Medium · 未驗證
- [ ] [Kth Largest Element In An Array](https://neetcode.io/problems/kth-largest-element-in-an-array?list=neetcode150) · Medium · 未驗證
- [ ] [Task Scheduler](https://neetcode.io/problems/task-scheduling?list=neetcode150) · Medium · 已有筆記（[查看](../problems/heap/task_scheduler.md)），待獨立驗證
- [ ] [Design Twitter](https://neetcode.io/problems/design-twitter-feed?list=neetcode150) · Medium · 未驗證
- [ ] [Find Median From Data Stream](https://neetcode.io/problems/find-median-in-a-data-stream?list=neetcode150) · Hard · 未驗證

## Backtracking（0/10 Verified）

- [ ] [Subsets](https://neetcode.io/problems/subsets?list=neetcode150) · Medium · 已有筆記（[查看](../problems/backtracking/subsets.md)），待獨立驗證
- [ ] [Combination Sum](https://neetcode.io/problems/combination-target-sum?list=neetcode150) · Medium · 已有筆記（[查看](../problems/backtracking/combination_sum.md)），待獨立驗證
- [ ] [Combination Sum II](https://neetcode.io/problems/combination-target-sum-ii?list=neetcode150) · Medium · 未驗證
- [ ] [Permutations](https://neetcode.io/problems/permutations?list=neetcode150) · Medium · 已有筆記（[查看](../problems/backtracking/permutations.md)），待獨立驗證
- [ ] [Subsets II](https://neetcode.io/problems/subsets-ii?list=neetcode150) · Medium · 未驗證
- [ ] [Generate Parentheses](https://neetcode.io/problems/generate-parentheses?list=neetcode150) · Medium · 未驗證
- [ ] [Word Search](https://neetcode.io/problems/search-for-word?list=neetcode150) · Medium · 已有筆記（[查看](../problems/backtracking/word_search.md)），待獨立驗證
- [ ] [Palindrome Partitioning](https://neetcode.io/problems/palindrome-partitioning?list=neetcode150) · Medium · 未驗證
- [ ] [Letter Combinations of a Phone Number](https://neetcode.io/problems/combinations-of-a-phone-number?list=neetcode150) · Medium · 未驗證
- [ ] [N Queens](https://neetcode.io/problems/n-queens?list=neetcode150) · Hard · 未驗證

## Tries（0/3 Verified）

- [ ] [Implement Trie Prefix Tree](https://neetcode.io/problems/implement-prefix-tree?list=neetcode150) · Medium · 未驗證
- [ ] [Design Add And Search Words Data Structure](https://neetcode.io/problems/design-word-search-data-structure?list=neetcode150) · Medium · 未驗證
- [ ] [Word Search II](https://neetcode.io/problems/search-for-word-ii?list=neetcode150) · Hard · 未驗證

## Graphs（0/13 Verified）

- [ ] [Number of Islands](https://neetcode.io/problems/count-number-of-islands?list=neetcode150) · Medium · 未驗證
- [ ] [Max Area of Island](https://neetcode.io/problems/max-area-of-island?list=neetcode150) · Medium · 未驗證
- [ ] [Clone Graph](https://neetcode.io/problems/clone-graph?list=neetcode150) · Medium · 已有筆記（[查看](../problems/bfs/clone_graph.md)），待獨立驗證
- [ ] [Walls And Gates](https://neetcode.io/problems/islands-and-treasure?list=neetcode150) · Medium · 未驗證
- [ ] [Rotting Oranges](https://neetcode.io/problems/rotting-fruit?list=neetcode150) · Medium · 未驗證
- [ ] [Pacific Atlantic Water Flow](https://neetcode.io/problems/pacific-atlantic-water-flow?list=neetcode150) · Medium · 未驗證
- [ ] [Surrounded Regions](https://neetcode.io/problems/surrounded-regions?list=neetcode150) · Medium · 未驗證
- [ ] [Course Schedule](https://neetcode.io/problems/course-schedule?list=neetcode150) · Medium · 未驗證
- [ ] [Course Schedule II](https://neetcode.io/problems/course-schedule-ii?list=neetcode150) · Medium · 已有筆記（[查看](../problems/topological-sort/course_schedule_ii.md)），待獨立驗證
- [ ] [Graph Valid Tree](https://neetcode.io/problems/valid-tree?list=neetcode150) · Medium · 未驗證
- [ ] [Number of Connected Components In An Undirected Graph](https://neetcode.io/problems/count-connected-components?list=neetcode150) · Medium · 未驗證
- [ ] [Redundant Connection](https://neetcode.io/problems/redundant-connection?list=neetcode150) · Medium · 未驗證
- [ ] [Word Ladder](https://neetcode.io/problems/word-ladder?list=neetcode150) · Hard · 未驗證

## Advanced Graphs（0/6 Verified）

- [ ] [Network Delay Time](https://neetcode.io/problems/network-delay-time?list=neetcode150) · Medium · 已有筆記（[查看](../problems/heap/network_delay_time.md)），待獨立驗證
- [ ] [Reconstruct Itinerary](https://neetcode.io/problems/reconstruct-flight-path?list=neetcode150) · Hard · 未驗證
- [ ] [Min Cost to Connect All Points](https://neetcode.io/problems/min-cost-to-connect-points?list=neetcode150) · Medium · 未驗證
- [ ] [Swim In Rising Water](https://neetcode.io/problems/swim-in-rising-water?list=neetcode150) · Hard · 未驗證
- [ ] [Alien Dictionary](https://neetcode.io/problems/foreign-dictionary?list=neetcode150) · Hard · 未驗證
- [ ] [Cheapest Flights Within K Stops](https://neetcode.io/problems/cheapest-flight-path?list=neetcode150) · Medium · 未驗證

## 1-D Dynamic Programming（0/12 Verified）

- [ ] [Climbing Stairs](https://neetcode.io/problems/climbing-stairs?list=neetcode150) · Easy · 未驗證
- [ ] [Min Cost Climbing Stairs](https://neetcode.io/problems/min-cost-climbing-stairs?list=neetcode150) · Easy · 未驗證
- [ ] [House Robber](https://neetcode.io/problems/house-robber?list=neetcode150) · Medium · 未驗證
- [ ] [House Robber II](https://neetcode.io/problems/house-robber-ii?list=neetcode150) · Medium · 未驗證
- [ ] [Longest Palindromic Substring](https://neetcode.io/problems/longest-palindromic-substring?list=neetcode150) · Medium · 未驗證
- [ ] [Palindromic Substrings](https://neetcode.io/problems/palindromic-substrings?list=neetcode150) · Medium · 未驗證
- [ ] [Decode Ways](https://neetcode.io/problems/decode-ways?list=neetcode150) · Medium · 未驗證
- [ ] [Coin Change](https://neetcode.io/problems/coin-change?list=neetcode150) · Medium · 未驗證
- [ ] [Maximum Product Subarray](https://neetcode.io/problems/maximum-product-subarray?list=neetcode150) · Medium · 未驗證
- [ ] [Word Break](https://neetcode.io/problems/word-break?list=neetcode150) · Medium · 已有筆記（[查看](../problems/dp/word_break.md)），待獨立驗證
- [ ] [Longest Increasing Subsequence](https://neetcode.io/problems/longest-increasing-subsequence?list=neetcode150) · Medium · 已有筆記（[查看](../problems/greedy/longest_increasing_subsequence.md)），待獨立驗證
- [ ] [Partition Equal Subset Sum](https://neetcode.io/problems/partition-equal-subset-sum?list=neetcode150) · Medium · 已有筆記（[查看](../problems/dp/partition_equal_subset_sum.md)），待獨立驗證

## 2-D Dynamic Programming（0/11 Verified）

- [ ] [Unique Paths](https://neetcode.io/problems/count-paths?list=neetcode150) · Medium · 未驗證
- [ ] [Longest Common Subsequence](https://neetcode.io/problems/longest-common-subsequence?list=neetcode150) · Medium · 未驗證
- [ ] [Best Time to Buy And Sell Stock With Cooldown](https://neetcode.io/problems/buy-and-sell-crypto-with-cooldown?list=neetcode150) · Medium · 未驗證
- [ ] [Coin Change II](https://neetcode.io/problems/coin-change-ii?list=neetcode150) · Medium · 未驗證
- [ ] [Target Sum](https://neetcode.io/problems/target-sum?list=neetcode150) · Medium · 未驗證
- [ ] [Interleaving String](https://neetcode.io/problems/interleaving-string?list=neetcode150) · Medium · 未驗證
- [ ] [Longest Increasing Path In a Matrix](https://neetcode.io/problems/longest-increasing-path-in-matrix?list=neetcode150) · Hard · 未驗證
- [ ] [Distinct Subsequences](https://neetcode.io/problems/count-subsequences?list=neetcode150) · Hard · 已有筆記（[查看](../problems/dp/distinct_subsequences.md)），待獨立驗證
- [ ] [Edit Distance](https://neetcode.io/problems/edit-distance?list=neetcode150) · Medium · 未驗證
- [ ] [Burst Balloons](https://neetcode.io/problems/burst-balloons?list=neetcode150) · Hard · 未驗證
- [ ] [Regular Expression Matching](https://neetcode.io/problems/regular-expression-matching?list=neetcode150) · Hard · 未驗證

## Greedy（0/8 Verified）

- [ ] [Maximum Subarray](https://neetcode.io/problems/maximum-subarray?list=neetcode150) · Medium · 未驗證
- [ ] [Jump Game](https://neetcode.io/problems/jump-game?list=neetcode150) · Medium · 未驗證
- [ ] [Jump Game II](https://neetcode.io/problems/jump-game-ii?list=neetcode150) · Medium · 未驗證
- [ ] [Gas Station](https://neetcode.io/problems/gas-station?list=neetcode150) · Medium · 未驗證
- [ ] [Hand of Straights](https://neetcode.io/problems/hand-of-straights?list=neetcode150) · Medium · 未驗證
- [ ] [Merge Triplets to Form Target Triplet](https://neetcode.io/problems/merge-triplets-to-form-target?list=neetcode150) · Medium · 已有筆記（[查看](../problems/greedy/merge_triplets_to_form_target.md)），待獨立驗證
- [ ] [Partition Labels](https://neetcode.io/problems/partition-labels?list=neetcode150) · Medium · 未驗證
- [ ] [Valid Parenthesis String](https://neetcode.io/problems/valid-parenthesis-string?list=neetcode150) · Medium · 未驗證

## Intervals（0/6 Verified）

- [ ] [Insert Interval](https://neetcode.io/problems/insert-new-interval?list=neetcode150) · Medium · 已有筆記（[查看](../problems/intervals/insert_interval.md)），待獨立驗證
- [ ] [Merge Intervals](https://neetcode.io/problems/merge-intervals?list=neetcode150) · Medium · 未驗證
- [ ] [Non Overlapping Intervals](https://neetcode.io/problems/non-overlapping-intervals?list=neetcode150) · Medium · 未驗證
- [ ] [Meeting Rooms](https://neetcode.io/problems/meeting-schedule?list=neetcode150) · Easy · 未驗證
- [ ] [Meeting Rooms II](https://neetcode.io/problems/meeting-schedule-ii?list=neetcode150) · Medium · 未驗證
- [ ] [Minimum Interval to Include Each Query](https://neetcode.io/problems/minimum-interval-including-query?list=neetcode150) · Hard · 未驗證

## Math & Geometry（0/8 Verified）

- [ ] [Rotate Image](https://neetcode.io/problems/rotate-matrix?list=neetcode150) · Medium · 已有筆記（[查看](../problems/array/rotate_image.md)），待獨立驗證
- [ ] [Spiral Matrix](https://neetcode.io/problems/spiral-matrix?list=neetcode150) · Medium · 未驗證
- [ ] [Set Matrix Zeroes](https://neetcode.io/problems/set-zeroes-in-matrix?list=neetcode150) · Medium · 已有筆記（[查看](../problems/array/set_matrix_zeroes.md)），待獨立驗證
- [ ] [Happy Number](https://neetcode.io/problems/non-cyclical-number?list=neetcode150) · Easy · 未驗證
- [ ] [Plus One](https://neetcode.io/problems/plus-one?list=neetcode150) · Easy · 未驗證
- [ ] [Pow(x, n)](https://neetcode.io/problems/pow-x-n?list=neetcode150) · Medium · 未驗證
- [ ] [Multiply Strings](https://neetcode.io/problems/multiply-strings?list=neetcode150) · Medium · 已有筆記（[查看](../problems/string/multiply_strings.md)），待獨立驗證
- [ ] [Detect Squares](https://neetcode.io/problems/count-squares?list=neetcode150) · Medium · 未驗證

## Bit Manipulation（0/7 Verified）

- [ ] [Single Number](https://neetcode.io/problems/single-number?list=neetcode150) · Easy · 未驗證
- [ ] [Number of 1 Bits](https://neetcode.io/problems/number-of-one-bits?list=neetcode150) · Easy · 未驗證
- [ ] [Counting Bits](https://neetcode.io/problems/counting-bits?list=neetcode150) · Easy · 未驗證
- [ ] [Reverse Bits](https://neetcode.io/problems/reverse-bits?list=neetcode150) · Easy · 未驗證
- [ ] [Missing Number](https://neetcode.io/problems/missing-number?list=neetcode150) · Easy · 未驗證
- [ ] [Sum of Two Integers](https://neetcode.io/problems/sum-of-two-integers?list=neetcode150) · Medium · 未驗證
- [ ] [Reverse Integer](https://neetcode.io/problems/reverse-integer?list=neetcode150) · Medium · 未驗證

