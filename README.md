# LeetCode Pattern Notes

以 **演算法 pattern** 為單位整理的 LeetCode 筆記。重點放在 pattern 層級的觀察（什麼時候用、為什麼複雜度是這樣），題目本身只是 reference material。

## 白板題面試流程

**釐清 → 推導 → 短 dry run → 實作 → 驗證**

| 階段 | 我在白板上要說清楚什麼？ |
|---|---|
| 1. 釐清 | 用自己的話重述輸出，確認會改變答案或解法的條件。 |
| 2. 推導 | 用一句話說明暴力解與瓶頸。從例子找出可省下的工作，解釋為什麼可以省、為什麼不漏解，再估時間與空間。 |
| 3. 短 dry run | 寫 code 前挑最容易出錯的一輪，說出更新前的狀態、這一步的判斷、更新後的狀態和貢獻。流程複雜時再寫 pseudocode。 |
| 4. 實作 | 按區塊說明目的，把剛才的狀態、邊界和更新順序寫成程式。 |
| 5. 驗證 | 按實際寫出的 code 跑一個正常案例和一個邊界案例，比對預期輸出。必要時單測 helper，最後確認實作的時間與空間成本。 |

**35 分鐘參考配速**。前 3 步約 10 分鐘，實作 18 分鐘，驗證 7 分鐘。卡住時先說「我已經確定什麼？還缺哪一步？」拿到提示後，回到自己的例子試一次。

### 兩次手跑各看什麼？

以 [LC 992](problems/sliding-window/subarrays_with_k_different_integers.md) 為例。

- **寫之前驗證想法。** 對 `[1, 2, 1, 3, 4]` 和 `k = 3`，只看 `r = 3`。至多三種有 4 個合法起點，至多兩種有 2 個，這一輪貢獻 `4 - 2 = 2`。
- **寫之後驗證程式。** 完整輸入應回傳 `3`。再單測 `atmost([1], 0)`，縮完後 `l = 1`、`r = 0`，應加 `0`。若漏寫 `+1`，兩趟相減時錯誤可能互相抵消。

[面試互動與評估方式](interview/README.md) · [待回訪清單](interview/sessions.md) · [題型覆蓋](interview/coverage.md)

## 結構

- `patterns/` — 每個 pattern 一個檔案或一個資料夾，放 pattern 層級的觀察，以及每題的三行摘要（Trigger / Insight / Pitfall）
  - 單一檔案：pattern 還沒分化出明顯變體
  - 資料夾：題目真的能分成 2+ 種**不同的子類**（核心技巧 / 迴圈結構 / invariant 不同）才拆——看的是能不能分類，不是題數
- `problems/<pattern>/` — 每題一個獨立檔案，放完整 write-up（trigger、insight、複雜度、code、pitfalls），由 pattern 檔的摘要連過來

## 使用方式

解完一題後，告訴 Claude 題目與 pattern，會自動 append 到對應檔案；新增 pattern 或拆分變體前都會先確認。

筆記格式由 `.claude/skills/leetcode-notes/SKILL.md` 定義，可用 `python .claude/skills/leetcode-notes/check.py` 檢查整個 repo 有沒有壞連結、漏摘要、跑掉的 section 或 index。

<!-- INDEX START -->
## Patterns

### [Array](patterns/array/README.md)
操作 1D / 2D 陣列；常見 follow-up 是把 O(n) 輔助空間壓到 O(1)，靠陣列自身位置承載資訊。
- [In-place Marker](patterns/array/in-place-marker.md)
- [In-place Transform](patterns/array/in-place-transform.md)

### [Backtracking](patterns/backtracking/README.md)
列舉解空間的樹狀搜尋，核心是「make choice → recurse → undo」。
- [Grid Backtracking](patterns/backtracking/grid-backtracking.md)
- [Subsets / Permutations](patterns/backtracking/subsets-permutations.md)

### [BFS](patterns/bfs/README.md)
按距離分層擴散的搜尋，除了等權最短路，也可用來完整走訪 connected component。
- [Graph Traversal](patterns/bfs/graph-traversal.md)
- [Multi-source BFS](patterns/bfs/multi-source-bfs.md)
- [State-space BFS](patterns/bfs/state-space-bfs.md)

### [Binary Search on Answer](patterns/binary-search.md)
用二分搜直接搜尋可能的 cost，透過單調的可行性判定找出第一個可行上限或最後一個可行下限。

### [DFS](patterns/dfs.md)
沿路深入探索圖的可達性與路徑資訊；以 visited 避免重複拜訪，並用明確的遞迴回傳值傳遞搜尋結果。

### [Dynamic Programming](patterns/dp/README.md)
把重疊子問題用表記下來，避免重複計算；典型訊號是純 recursion 會 TLE。
- [Grid State Reachability](patterns/dp/grid-state-reachability.md)
- [0/1 Knapsack](patterns/dp/knapsack-01.md)
- [Unbounded Knapsack](patterns/dp/knapsack-unbounded.md)
- [String Partition](patterns/dp/string-partition.md)
- [Two-Sequence](patterns/dp/two-sequence.md)
- [Weighted Interval Scheduling](patterns/dp/weighted-interval-scheduling.md)

### [Frequency Counting](patterns/frequency-counting.md)
先掃一遍把每個元素出現幾次記下來，再從計數表推答案；最常見形式是 bottleneck min——用一袋字元重複拼目標字，能拼幾組卡在最稀缺的字母上。

### [Greedy](patterns/greedy.md)
每步做當下最佳選擇、不回頭，靠 exchange argument 證明 local optimal → global optimal；最常見形式是 sort 後依序貪心取用。

### [Greedy + Stack](patterns/greedy-stack.md)
用 stack 暫存已讀元素，貪心決定何時吐出，建構字典序最佳的輸出；關鍵在 flush 條件——比較 top 與剩餘未讀部分的極值。

### [Heap / Priority Queue](patterns/heap.md)
動態取集合極值；當每個 step 後集合會變動又得再次取極值時，比 sort 更划算。

### [Intervals](patterns/intervals.md)
處理依起點排序的區間；利用順序把資料拆成「左側、重疊、右側」三個 phase，避免對每個區間重做完整判斷。

### [Linked List](patterns/linked-list/README.md)
操作 singly / doubly linked list；許多題能藉「改寫 node 指標欄位」達到 O(1) 額外空間。
- [Deep Copy](patterns/linked-list/deep-copy.md)
- [In-place Rewiring](patterns/linked-list/in-place-rewiring.md)

### [Merge Sort](patterns/merge-sort.md)
分治後合併已排序的子區間，在 Merge 時同步統計原始索引對應的跨區間大小關係。

### [Monotonic Stack](patterns/monotonic-stack.md)
用單調的 stack 存住「還在等答案的元素」，pop 的那一刻就是答案定案的那一刻；用於 next greater / smaller 與「以某元素為極值能延伸多遠」類問題。

### [Prefix Sum](patterns/prefix-sum.md)
把連續區間轉成兩個前綴狀態的差；搭配 Hash Map 的最早 Index／Frequency，或 Monotonic Deque 管理歷史候選。

### [Sliding Window](patterns/sliding-window.md)
用左右指針框出連續區間並隨掃描滑動，把「枚舉所有 subarray/substring」壓成線性掃描；靠增量維護視窗狀態避免重算。

### [String](patterns/string/README.md)
字串為主要輸入、操作集中在字元層級而非 array random access；解析、模擬大數運算、模式比對等。
- [Pattern Matching (KMP)](patterns/string/pattern-matching.md)
- [Simulation](patterns/string/simulation.md)
### [Topological Sort](patterns/topological-sort.md)
依 directed dependencies 輸出合法順序；使用 indegree + Queue 或 DFS Postorder，並偵測 cycle。

### [Tree](patterns/tree.md)
依層或路徑走訪樹，按題意追蹤節點的深度、位置或子樹資訊。

### [Two Pointers](patterns/two-pointers.md)
從兩端往內掃，用極值判斷哪些配對能一次計入或排除，再移動已處理完的端點。

### [Union-Find](patterns/union-find.md)
動態合併 Connected Components，透過 Root 維護 Component Size；Union by Size + Path Compression 將查找攤銷成本壓得接近常數。

<!-- INDEX END -->
