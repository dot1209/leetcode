# Merge Sort

## When to Use

需要計算原始索引順序相關的跨區間配對，例如逆序對、右側較小元素數量；分治後左右各自排序，能讓跨區間計數從逐對比較變成線性掃描。

## Typical Complexity

**Time:** O(n log n) — 遞迴深度 O(log n)，每層總共線性合併 O(n) 個元素。
**Space:** O(n) — 暫存陣列與原始索引資訊；遞迴堆疊 O(log n)。

## Template Code

以下只保留演算法骨架，並非 LC 315 的完整解答。

```cpp
void mergeSort(int left, int right) { // [left, right)
    if (right - left <= 1) return;
    int mid = left + (right - left) / 2;
    mergeSort(left, mid);
    mergeSort(mid, right);
    // Merge two sorted halves while maintaining the needed invariant.
    // Copy the merged range back for the parent recursion.
}
```

## Pitfalls

- 若題目關心原始位置，排序時必須保留原始 Index。
- 比較運算子的 Tie-breaking 會影響嚴格不等式的計數正確性。
- 子區間排序完成後才能進行線性 Merge Counting，且記得回寫供上層使用。
- 跨層計數需累加，不能覆寫之前已經得到的答案。

---

## Problems

### [[315] Count of Smaller Numbers After Self](../problems/merge-sort/count_of_smaller_numbers_after_self.md)
**Complexity:** Time O(n log n), Space O(n)（推導完成；尚未獨立實作）
- **Trigger:** 統計每個 Index 右側嚴格較小元素的數量。
- **Insight:** 依原始 Index 分割；合併已排序兩半時，記錄已取出的右半部元素數，累加到左側答案。
- **Pitfall:** 相等先取左側；保留 Original Index；BST 計數可行但未平衡時最壞 O(n²)。
