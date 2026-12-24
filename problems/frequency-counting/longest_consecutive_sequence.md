# [128] Longest Consecutive Sequence
**Pattern:** [Frequency Counting](../../patterns/frequency-counting.md)（Hash Set 記錄是否出現）
**Complexity:** Average Time O(n), Worst-case Time O(n²), Auxiliary Space O(m)
**Link:** https://leetcode.com/problems/longest-consecutive-sequence/

## Trigger Signals

數值必須連續，原陣列順序不限。值域從 `-10^9` 到 `10^9`，直接用值當陣列索引太浪費。重複值不增加長度，只要能查某個數有沒有出現。

## Core Insight

「先知道數列的起點，才繼續談後面的長度。」我選擇由大往小找，所以 **`x + 1` 不存在才從 `x` 出發**。第二輪直接遍歷 `unordered_set`，省去原本想存的索引，也讓每個起點只出現一次。

手跑 `[3, -1, 2, 0, 3, 7, 1]` 時，從 `3` 依序找到 `2, 1, 0, -1`，查不到 `-2` 時長度是 5。另一段只有 `7`，長度是 1。兩段取最大值得 5，與集合的走訪順序無關。

## Why It's Correct

每個極大連續區間 `[a, b]` 只有 `b` 的下一個整數不在集合裡，所以只有 `b` 會開始搜尋。往下走時，`len` 始終等於已確認的區間 `[x, b]` 的長度。第一次查不到 `x - 1` 時，`x == a`，整段剛好被量一次。所有區間取最大值即為答案，空集合保留初值 0。

## Complexity Analysis

令 `n` 為輸入長度，`m` 為不同元素個數，`k` 為極大連續區間數。先數查詢次數，再算每次查詢成本。

| 第二輪的操作 | 次數 |
|---|---:|
| 對每個不同值查 `x + 1` | `m` |
| 查 `x - 1` 成功，每段長度減一後加總 | `m - k` |
| 查 `x - 1` 失敗，每段結束一次 | `k` |

共 `2m` 次 `count`。只有 `k` 個起點，但要檢查全部 `m` 個值。加上建表的 `n` 次插入，平均時間 O(n)。若大量雜湊碰撞，單次操作最壞可達 O(m)，整體最壞 O(n²)。集合使用 O(m) 額外空間。

## Solution Code

### 我的 C++17 原始 AC Code

```cpp
class Solution {
public:
    int longestConsecutive(vector<int>& nums) {
        unordered_set<int> us;
        for (auto x: nums) {
            us.insert(x);
        }
        int res = 0;
        for (auto x: us) {
            if (us.count(x+1) == 1) {
                continue;
            }
            int len = 1;
            while (us.count(x-1) == 1) {
                x--;
                len++;
            }
            res = max(res, len);
        }
        return res;
    }
};
```

## Alternatives / Optimization

如果放寬線性時間限制，可以先排序，再跳過相等值、遇到斷點就重新計長。排序法最壞 O(n log n)，可避免雜湊碰撞造成的退化，原地排序會改變輸入順序。

## Pitfalls

- `[4, 4, 4, 3, 2, 1]` 若第二輪仍掃原陣列，會從 `4` 重走三次。只在建表時去重還不夠。
- `for (auto x: us)` 取得整數副本，`x--` 不影響集合或迭代器。
- 最小與最大查詢值為 `-1000000001` 和 `1000000001`，都在 32 位元有號整數範圍內。`len` 至多為 `100000`。

### 驗證

- 實作後手跑 `[1000000000, 999999999, 1000000000, -1000000000]`，確認長度 2、內部元素會跳過，並判斷不會溢位。本人回報 AC。
- 另以 C++17 和 UBSan 對照排序去重解。11 組指定案例涵蓋空陣列、單元素、重複起點、值域邊界和十萬筆輸入。再窮舉長度 0 到 7、值域 `[-2, 2]` 的 97,656 組陣列，全部通過。

## Related Problems

- [[347] Top K Frequent Elements](top_k_frequent_elements.md) — 同樣先建立查詢表。這題只需要知道值是否存在，LC 347 還要保留次數。
