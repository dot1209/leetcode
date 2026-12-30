# Google L4 — Coverage & Mastery

此表追蹤題型掌握度，**不單獨決定每日出題範圍**。Phase 1 的實際候選題、各題進度、目前學習位置以 [NeetCode 150 進度表](neetcode150.md) 為準；每日選題必須先讀該表，再以本表評估弱點與前置技能。逐題 Verified 以不看題解、不接受演算法提示的獨立推導、實作及測試為準，曾解過亦可；本表的 Pattern Mastery 另以陌生變形的獨立完成與跨題遷移能力判定。個別題目的卡點與練習方式見[待回訪清單](sessions.md)。

| 領域 | 已有練習證據 | 目前判定 | 下一個驗證方向 |
|---|---|---|---|
| Array / Hash / Prefix Sum | [49](../problems/frequency-counting/group_anagrams.md) 回報 AC（Frequency Encoding + Hash），有語法協助；[347](../problems/frequency-counting/top_k_frequent_elements.md) 回報 AC（Bucket Sort），有界整數頻率作 Index 的觀察需引導；[36](../problems/frequency-counting/valid_sudoku.md) 自行設計固定值域 Row、Column、Block 狀態並回報 AC，口述零基 Index 需提醒；36 的動態更新延伸題經引導完成 Threshold Crossing 與全域衝突計數，本地測試通過。[128](../problems/frequency-counting/longest_consecutive_sequence.md) 自行推導由大往小的起點條件並寫出 Hash Set 解法，經反例釐清重複起點，提示後修正查詢次數與碰撞成本。[242](../problems/frequency-counting/valid_anagram.md) 無演算法提示完成固定字元值域的 Frequency Difference Array、最壞複雜度及手跑，本地測試通過（曾解過）。[1](../problems/frequency-counting/two_sum.md) 自行推導先查再存的補數表並實作 AC，正確區分平均 O(n)、最壞 O(n²) 與額外空間 O(n)。重複鍵的證明經反例釐清。[配對計數追問](../problems/frequency-counting/two_sum.md#follow-ups) 自行推導補數頻率與依右端點計數，經反例修正重複鍵累加及命中時的更新。修正版通過本地測試（Minor Hint）。525、437 有筆記，1590 回報 AC | Minor Hint / AC（1、49、36、128，其中 36 曾解過）、Major Hint / AC（347）。242 Independent / Verified（曾解過，本地測試通過，平台 AC 未確認），UTF-8 Follow-up（Minor Hint／口述）能正確分析 Hash Collision，變長編碼需提示；本領域仍需陌生題的跨題遷移證據 | 在 NeetCode 150 的另一個陌生 Arrays & Hashing 題目，獨立說明每個鍵保存的資訊，逐一核對查詢命中與未命中時的更新，並分析總操作次數與單次最壞成本，完成 C++17 與邊界測試；另驗證能否自行利用有界整數值域省去比較排序，以及增量統計中每次狀態轉換是否完整。 |
| Sliding Window | 1493 二元版與 992 回報 AC，2444 曾需引導 | Guided（992、2444） | 驗證能否從單調性推導合法起點範圍與批次計數。 |
| Monotonic Stack / Deque | 239、862 有筆記，907 回報完成，1856 回報 AC | Guided（907、1856） | 驗證相同值歸屬、邊界定義與更新順序。 |
| Graph BFS / DFS | 133、1293、743、934 等已有練習 | 有覆蓋，獨立性待驗證 | Complete Transition：Discover → Mark/Create → Enqueue/Push → Process；陌生 Graph 變形。 |
| Union-Find | [827](../problems/union-find/making_a_large_island.md) 主題已 AC，追問曾修正舊 Size 的解釋 | Independent AC 證據（單題） | 區分 Root Size 的正確性與 Union by Size 對樹高的影響。 |
| Binary Search | 410 有筆記，2563 第 k 小追問尚未實作 | 變形不足 | 標準邊界、Answer Space 可行性證明與新題獨立實作。 |
| Trees / BST / Tree DP | 124 已練，310 經提示完成 Leaf Trimming 並回報 AC | Guided AC（310），獨立性待驗證 | 用陌生樹題驗證能否自行證明分層移除的正確性、區分本輪大小與剩餘點數。另測 LCA、BST、Tree DP／Rerooting。 |
| Dynamic Programming | 1235、115、416、2328 型的筆記／練習 | 有覆蓋，進階 State Modeling 待驗證 | 新 DP 問題的 State、Transition、初始化、最終讀取。 |
| Trie | 無獨立題目筆記 | Unverified | Trie 建構、查詢及延伸變形。 |
| Two Pointers / Sorting | [2563](../problems/two-pointers/count_the_number_of_fair_pairs.md) 自行提出排序與雙指標，C++ 通過本地測試，平台 AC 未確認 | Guided（2563） | 用新題驗證能否自行放寬條件、列出合法索引範圍，並證明每次移動端點都不重不漏。 |
| Divide & Conquer | 315 已自行想到 Merge Sort 跨區間計數；完整 Code 由面試官提供 | In Progress（315 尚未獨立 AC） | 不看提示寫完 Merge Sort + Counting；證明右側計數不重複，驗證相等值及回寫。 |
| Greedy / Heap / Intervals | 1353、743、57、1899 等筆記 | 有覆蓋，證明需抽驗 | 交換論證、最小／最大候選更新、排序依據。 |
| Backtracking | 39、46、78、79 等筆記 | 有覆蓋，進階剪枝未驗證 | 陌生約束與剪枝方案。 |
| Graph MST / Advanced Shortest Path | Dijkstra 有筆記；MST 缺獨立題 | MST Unverified | MST、含限制條件的最短路。 |
| Bit Manipulation / Bitmask | XOR State DP 有紀錄 | 獨立 Bitmask 題型 Unverified | 基本 Bitmask 狀態與合法性驗證。 |
| Segment Tree / Fenwick Tree | 無獨立題目筆記 | Unverified（次優先） | Range Query／Update 動態問題。 |
| Math / Counting / Combinatorics | 部分題使用計數技巧 | 未系統驗證 | Count-by-Contribution、組合計數及模運算。 |

## Phase 1 進度同步規則

- **唯一題單／當前位置：** [neetcode150.md](neetcode150.md)。目前在 **Arrays & Hashing**，逐題進度 **1/150 Verified**；已有筆記不代表已掌握。
- **每日出題順序：** 先查進度表定位題型及未驗證候選題 → 對照本檔弱點和 [sessions.md](sessions.md) 的七天去重 → 確認題目屬於 NeetCode 150 → 才出題。
- **結束時同步：** 題目狀態與進度數先更新 neetcode150.md；只有形成新的題型掌握／缺口證據才改 coverage.md；待回訪細節只寫 sessions.md，三檔不可矛盾。
