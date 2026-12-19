# [315] Count of Smaller Numbers After Self
**Pattern:** [Merge Sort](../../patterns/merge-sort.md)
**Complexity:** Time O(n log n), Space O(n)（預定最佳解法，尚未獨立實作）
**Link:** https://leetcode.com/problems/count-of-smaller-numbers-after-self/

> 狀態：In Progress。今天完成解法推導，但未獨立完成 Merge Sort 的 C++17 實作；下次回訪再寫 Code 與驗證，不能標記 AC。

## Trigger Signals

對每個原始位置 `i`，計算右側 `j > i` 且 `nums[j] < nums[i]` 的數量。這是以每個位置為答案的逆序對（inversion）計數變形；不是只找最近一個較小元素。

## Core Insight

### 今天的探索：Stack → BST → Merge Sort

1. **Monotonic Stack：** 很適合找 Next Smaller，卻不能單靠一般 stack 狀態，直接回答右側總共有幾個較小元素。
2. **由右往左建立 BST：** 當前結構只包含已處理的右側元素。每個 Node 維護 `less = 左子樹大小`；往右搜尋時加上 `1 + less`，相等時回傳累積值加上當前 `less`。相等值插在右邊，符合嚴格小於的需求。
3. **BST 的效能反例：** 普通 BST 無法保證平衡；已排序或大量相等的測資會讓樹退化。實際提交遭遇 TLE，最壞插入與查詢可達 O(n)，總時間 O(n²)。自平衡 BST 搭配 subtree size（Order Statistic Tree）理論上可行，但 Rotation 後須維護 metadata，手刻成本過高。
4. **改用 Merge Sort：** 仍保留「計數」思路，但使用 Merge 時左右子區間已排序的資訊；跨半區的合法配對在同一層只需線性掃描。

### Merge Sort 要保留的兩個性質

- **依原始 Index 分割：** 左半部元素的原始位置一定在右半部前面，即使兩邊內部各自排序，左右半區的來源關係仍不變。
- **Merge 前左右各自已排序：** 兩個 Pointer 才能判斷整批未處理元素的大小關係，不需逐對比較。
- 每筆元素保留 `{value, originalIndex}`，答案更新到 `res[originalIndex]`。

### Merge 的關鍵狀態

`rightCount` 是這次 Merge 中，**已經從右半部取走的元素數**；依照排序與合併規則，這些數都嚴格小於目前尚未取走的左側數值。

- `left[i] <= right[j]`：先取左側，將 `rightCount` **加到** `res[originalIndex]`。
- `left[i] > right[j]`：先取右側，`rightCount++`。
- 右半部先耗盡：剩餘左側每筆仍要加上 `rightCount`。
- 相等時先取左側，避免將相等值誤計為嚴格小於。
- 用 `+=` 而非 `=`，因為同一位置的答案會在不同 Merge 層級累積。

例：Left = [3,5]、Right = [2,4]。先取 2，則 3 得 +1；再取 4，則 5 得 +2，不能只算本次擋住它的 4。

## Why It's Correct

每一對 `(i,j)` 且 `i<j` 的原始索引，恰好在 Merge Sort 的某一層被分到不同半區，成為該層的跨區間配對；在更低層它們仍屬不同未合併區塊，在更高層已經同屬某一半，因此不會重複計算。由兩個已排序的子區間合併，`rightCount` 精確記錄先於當前左側元素取出的右側較小元素，故該層只計入符合數值條件的配對。

## Complexity Analysis

- Merge Sort 深度 O(log n)，每層 Merge 的總工作量 O(n)，總時間 **O(n log n)**，最壞情況也成立。
- Merge 暫存陣列與保存索引的陣列為 O(n)；遞迴深度 O(log n)，總額外空間 **O(n)**。
- 相較之下，未平衡 BST 在單側鏈狀時最壞 O(n²)，且插入遞迴深度可達 O(n)。

## Solution Code

**待回訪完成。** 今天僅推導 Merge Sort + Counting，不保存面試官提供的完整範例程式作為自己的 AC 解法。下次自行寫出 C++17，包括原始索引、暫存陣列、`rightCount`、剩餘元素處理與 Copy Back。

## Alternatives / Optimization

- **Order Statistic Tree：** 平衡 BST 維持子樹大小；插入／查詢 O(log n)，但 Rotation 時要修正 subtree metadata。
- **Fenwick Tree / BIT：** Coordinate Compression 後，從右往左先 `query(rank - 1)` 再 `update(rank, +1)`，每步 O(log n)。
- **Segment Tree：** 壓縮後做 Point Update 與 Range Sum，O(n log n)，相較 BIT 實作較繁。

## Pitfalls

- **原始 Index 不可遺失：** Merge Sort 改變排序順序，但結果仍必須寫回原始位置。
- **嚴格小於，非小於等於：** `left <= right` 時先取左邊；尤其驗證 `[2,2]`。
- **計數累加：** `rightCount` 不只影響目前左指標，也影響其後的左半部元素。
- **Copy Back：** Merge 先寫 `temp`，必須回寫 `arr`，上層才會收到已排序區間。
- **BST 的 correctness 不等於 performance：** 寫 Code 前要檢查輸入限制與最壞樹高。
- **BST C++ lifetime：** 不能把迴圈區域 `Node` 的位址長期存入樹；動態配置還需正確釋放。

## Side Notes

- 原先 BST Code 的 `query` 相等分支，必須回傳 `accumulatedLess + root->less`，不能丟掉路徑上已累加的計數。
- 這輪反覆 Dry Run 檢查了 `[5,2,6,1]`、重複數值與退化 BST；最後的 Merge Sort Code 由面試官提供，尚無本人獨立 AC 證據。
- 面試學習重點：演算法正確性、Worst-Case Complexity、實作成本是三個不同的評估面向。

## Related Problems

- [493] Reverse Pairs — Merge Sort 跨區間配對統計，改為處理 `nums[i] > 2*nums[j]`。
- [327] Count of Range Sum — 利用 Prefix Sum 與 Merge Sort 統計範圍內的差值。
