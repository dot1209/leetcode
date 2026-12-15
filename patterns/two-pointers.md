# Two Pointers

## When to Use

要求一對元素，且能用一端的極值判斷整批候選是否符合條件時，可以從兩端往內掃。若要先排序，先確認重排後仍能辨認每對元素，且相對順序不影響答案。

## 決定移動哪一端

每次移動前先回答「這個端點剩下的所有選擇，我都處理完了嗎？」對排序後的兩數和，固定一端，另一端往右移只會讓總和增加或持平。

| 目標 | 兩端的和已符合條件時怎麼做？ |
|---|---|
| 是否存在和等於 `t` 的配對 | 找到一組就能結束。 |
| 有幾對的和不超過 `t` | 最大的右端都合法，固定左端一次計入整批，再移動左端。 |
| 有幾對的和在閉區間 `[a, b]` | 對整數和分別數至多 `b` 與至多 `a-1`，取差。若 `a == b`，就能數恰好等於該值的配對。 |

## Typical Complexity

- **Time:** 已排序時為 O(n)。每次移動一端都讓候選區間縮短，兩端合計最多移動 `n-1` 次。若需要排序，總時間為 O(n log n)。
- **Space:** 僅指標和計數為 O(1)。若使用 `std::sort`，常見實作另需 O(log n) 的呼叫堆疊。

## Template Code

輸入已依非遞減順序排列，回傳和不超過門檻的索引配對數。

```cpp
long long countAtMost(const vector<int>& a, long long limit) {
    int l = 0, r = static_cast<int>(a.size()) - 1;
    long long count = 0;
    while (l < r) {
        if (static_cast<long long>(a[l]) + a[r] > limit) {
            --r;
        } else {
            count += r - l;
            ++l;
        }
    }
    return count;
}
```

## Pitfalls

- 先分辨要數不同的值組合，還是不同的索引配對。只有前者可以直接跳過同值候選。
- 先列合法索引範圍再算長度。配對通常要求兩個位置相異，計入自己會多算一組。
- 若題目依賴原始前後順序，先證明排序可行。原始索引的差或先後關係可能會改變答案。

---

## Problems

### [[2563] Count the Number of Fair Pairs](../problems/two-pointers/count_the_number_of_fair_pairs.md)
**Complexity:** Time O(n log n), Space O(log n) typical with std::sort
- **Trigger:** 計算兩數和落在閉區間內的索引配對數，重複元素分開計算。
- **Insight:** 固定左端先數和不超過門檻的整批配對，再扣掉低於下界的部分。
- **Pitfall:** 合法右端從 `l+1` 開始。加完 `r-l` 要移除已結算的左端。
