# Google L4｜待回訪清單

[NeetCode 150 進度／選題位置](neetcode150.md) · [待續追問](#待續追問) · [換題驗證](#換題驗證) · [最近七天](#最近七天) · [題型覆蓋](coverage.md)

**每日選題先檢查 [NeetCode 150 進度表](neetcode150.md)；本檔只提供最近七天去重與回訪優先級，不可取代題單。**

先讀「上次」，試著自己回答「下次」。需要看完整解法時，再點題名。

## 待續追問

### [238｜Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/) · In Progress

- **上次**　題敘提前透露解題方向。已說明半開區間及首尾初值，停在複雜度分析前，未實作或測試。
- **下次**　間隔完整七天後，用中性題敘重新獨立推導，完成 C++17 與測試。

### [2563｜第 k 小的 Pair Sum](../problems/two-pointers/count_the_number_of_fair_pairs.md#follow-ups) · In Progress

- **上次**　已經有 `F(t)` 能數出和不超過 `t` 的配對。對 `[1, 3, 5, 7]`，計數直接從 2 跳到 4，所以找第 3 小時等不到 `F(t) == 3`。
- **下次**　從「第一個讓 `F(t) >= k` 的整數」接著做。用這組資料手跑一輪，說明哪一邊要保留 `mid`，再寫出二分搜尋。

### [1493｜刪一個元素，最長連續區段](../problems/sliding-window/longest_subarray_of_1s_after_deleting_one_element.md#follow-ups) · In Progress

- **上次**　二元版已 AC。換成任意整數後，目標是刪掉一個元素，讓剩下的連續區段全部相同。已討論合法條件，還沒實作。
- **下次**　試著讓同一套程式處理 `[2, 2, 7, 2]` 和 `[2, 2, 2]`。說明怎麼判斷何時縮窗，以及全相同時為何仍要少算一個。

### [315｜Count of Smaller Numbers After Self](../problems/merge-sort/count_of_smaller_numbers_after_self.md) · In Progress

- **上次**　先排除普通 Monotonic Stack，接著自行設計由右往左插入的 BST + 左子樹大小 `less`，處理相等值、累積路徑計數與 C++ 物件生命週期；實作在遞增且大量重複值的測資 TLE，原因是 BST 退化成 O(n²)。我自行想到 Merge Sort 跨左右區間計數，但累積 `rightCount` 的細節經提示補足；最終 Code 由面試官提供，**未獨立 AC**。
- **下次**　不看範例，先用 `[5,2,6,1]`、`[2,2,1]` 解釋 `rightCount`、Tie-breaking 與 Original Index，再獨立寫完整 C++17 Merge Sort + Counting；測試重複值、排序／逆排序、單元素與剩餘區間回寫，說明 O(n log n) 保證。

## 換題驗證

### [1｜Two Sum](../problems/frequency-counting/two_sum.md) · Minor Hint / AC

- **上次**　原題用 `insert` 保留最早索引，唯一解仍可有重複鍵。[計數追問](../problems/frequency-counting/two_sum.md#follow-ups) 想到存次數，但初版手跑照著預期走，漏看重複插入無效、命中時加錯鍵。提示後修正，本地測試通過。
- **下次**　先說明每個鍵代表什麼。用目標 `6` 的 `[2,2,4,4]` 和 `[2,4,2]` 逐行核對查詢、累加及寫回，指出哪一步必須每輪執行。

### [128｜Longest Consecutive Sequence](../problems/frequency-counting/longest_consecutive_sequence.md) · Minor Hint

- **上次**　自己想到由大往小找，`x + 1` 不存在才出發。用重複起點的反例後改掃集合，C++17 自行實作 AC。曾把起點個數當作判斷次數，並把雜湊最壞時間說成 O(n log n)。
- **下次**　換題時先數外層判斷、內層成功與失敗各幾次，再乘上單次操作的平均與最壞成本。用重複值測試是否會重做同一段工作。

### [36｜Valid Sudoku](../problems/frequency-counting/valid_sudoku.md) · Minor Hint

- **上次**　自行將三次檢查合為每格一次，算出 Block ID，使用固定值域的三張出現表。復盤時發現不必依 Block 順序遍歷，只要由座標算出 ID。原始 Code 回報 AC，但手跑曾反覆把數字值當零基 Index。動態更新 Follow-up 先想到 Frequency + Conflict Map，再經提示改用全域衝突計數；曾漏更新 Block、誤判 Threshold Crossing，初版另漏寫回 Board 等狀態維護。修正版通過本地測試。
- **下次**　不看提示，說明 `invalid_cnt` 對應的 Invariant，手跑頻率 1 → 2 → 3 → 2 → 1；完整處理空格、替換、同值更新，檢查 Row、Column、Block 與 Board 四份狀態同步、零基 Index、回傳條件。再以陌生題驗證增量計數。

### [347｜Top K Frequent Elements](../problems/frequency-counting/top_k_frequent_elements.md) · Major Hint

- **上次**　先想到頻率排序與 Heap，但大小為 K 的 Max-Heap 無法直接淘汰最低頻者，且漏算掃描全部不同元素的成本。經提示才從頻率範圍推導 Array Index 隱含排序；最終獨立實作、回報 AC，手跑時曾把元素值誤當頻率。
- **下次**　換題獨立辨認有界整數鍵能否直接作 Index（Counting／Bucket Sort），說明值域而非 K 決定容量；分析建立 Bucket、倒序掃描與 Hash Collision 的完整成本。

### [49｜Group Anagrams](../problems/frequency-counting/group_anagrams.md) · C++ Move Semantics 待回訪

- **上次**　能自行將 `const auto& [k, v]` 改成 `auto& [k, v]`，讓 `std::move(v)` 可觸發 Move Construction；但需要提示才能區分 `const T&&` 與 `T&&`，也曾誤認被 Move 後必為空。
- **下次**　不看提示，解釋 `std::move(const T&)` 的型別、Copy/Move Constructor 的選擇，以及 moved-from state 的保證。主題維持 Minor Hint / AC，不算 Verified。

### [2563｜Count the Number of Fair Pairs](../problems/two-pointers/count_the_number_of_fair_pairs.md) · Major Hint

- **上次**　我想到排序和雙指標，但兩端相加合法時，移哪邊都像會漏算。提示先拿掉下界後才接上批次計數，口述時還把自己算成一對。
- **下次**　換一題有上下界的計數題，自己決定先放寬哪個限制。移動指標前，列出這輪算過的索引，說明為什麼沒有漏掉其他組合。

### [992｜Subarrays with K Different Integers](../problems/sliding-window/subarrays_with_k_different_integers.md) · Major Hint

- **上次**　固定右端後，起初只算到一個合法起點。後來漏寫的 `+1` 又在兩次相減時抵消，光看最終答案看不出錯。
- **下次**　從「恰好 K」自行推回兩次單邊計數。對照 2563，哪一題可以讓左右端點相同？再用 `[1]`、上限 0 單測 helper。

### 2444｜Count Subarrays With Fixed Bounds · Major Hint

- **上次**　需要引導才能把「最小值和最大值都要出現」轉成固定右端後可選的起點範圍。
- **下次**　用 `[1, 3, 5, 2, 7, 5]`、上下界 1 和 5，比較右端指向數值 2 及最後一個 5 時的合法起點。遇到 7 後，哪些舊位置還能用？

### [1856｜Maximum Subarray Min-Product](../problems/monotonic-stack/maximum_subarray_min_product.md) · Major Hint

- **上次**　提示固定最小值後，我能用「全是正數」解釋為何取最寬區間。實作時混用了閉區間和半開區間，右端差了一格。
- **下次**　用 `[1, 3, 3]` 分別寫出兩個 3 的左右阻擋位置，再把可用範圍轉成半開區間。指出要用哪兩個 prefix sum 相減。

### [907｜Sum of Subarray Minimums](../problems/monotonic-stack/sum_of_subarray_minimums.md) · Major Hint

- **上次**　我習慣把 pop 和 push 綁在一起，等到要讀左邊界時，棧頂已經是自己。遇到相同最小值時，也不確定誰負責跨過兩者的子陣列。
- **下次**　只用 `[3, 3]` 的三個子陣列，逐一指派貢獻。說明何時讀棧頂、兩側比較為何不同，並驗證沒有重算或漏算。

### [310｜Minimum Height Trees](../problems/topological-sort/minimum_height_trees.md) · Major Hint

- **上次**　我知道葉節點的 degree 是 1，但把 queue 裡的葉子數當成剩餘節點數。一條六個節點的鏈，第一輪就只有兩片葉子。
- **下次**　逐輪列出「這輪移除幾個」與「整棵樹還剩幾個」。解釋為什麼要剝完同一層，以及最好的根為何仍留在樹裡。

### [1590｜Make Sum Divisible by P](../problems/prefix-sum/make_sum_divisible_by_p.md) · Major Hint

- **上次**　我想到用前綴餘數查表，也知道求最短要保留最新位置，但從式子寫成 code 時把減法順序顛倒了。
- **下次**　從「刪掉後剩下的總和可整除」重新推導要查的餘數。挑一個相減為負的例子，驗證 C++ 取餘數和不能刪整段這兩個邊界。

### [133｜Clone Graph](../problems/bfs/clone_graph.md) · 實作疏漏

- **上次**　鄰居的複本已經建好，卻忘了放進 queue。只看起點與第一個鄰居，連線看起來仍然正確。
- **下次**　用三個點的鏈 `1 ↔ 2 ↔ 3` 手跑實際程式。指出哪一行保證下一個點會被處理，並檢查最遠的點有沒有出現在結果。

## 最近七天

只供出題去重。以台灣時間最近一次出題或實作為準，跨午夜可見八個日期。滿七天後移除此處的題號，待回訪項目另行判定。

| 日期 | 題號 |
|---|---|
| 2026-12-30 | 1 |
| 2026-12-28 | 238、271、242、217 |
| 2026-12-25 | 128 |
