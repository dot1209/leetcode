# [1856] Maximum Subarray Min-Product
**Pattern:** [Monotonic Stack](../../patterns/monotonic-stack.md)
**Complexity:** Time O(N), Space O(N)
**Link:** https://leetcode.com/problems/maximum-subarray-min-product/

## Trigger Signals

題目要最大化子陣列的「最小值 × 區間和」。Prefix sum 可以把每次區間求和降到 O(1)。固定左端點並逐步更新最小值，仍有 O(N²) 個區間要檢查。

## Core Insight

固定一個元素當最小值。只要區間包含它，而且沒有包含更小的元素，這些區間就能共用同一個最小值。陣列全是正整數，固定最小值之後，擴張區間一定增加區間和，所以每個位置只要取它能代表的最寬區間。

單調棧找邊界，prefix sum 算區間和，最後從 N 個乘積取最大值。

## Why It's Correct

左掃 pop 掉大於或等於 `nums[i]` 的候選，剩下的棧頂是左邊最近的嚴格較小值。右掃只 pop 掉嚴格大於 `nums[i]` 的候選，剩下的棧頂是右邊最近的小於或等於值。兩側找到的阻擋位置都排除。若棧為空，對應區間可以延伸到陣列的該側末端。

任取一個子陣列，選其中**最右邊的最小值**當代表。左側可以跨過相等值，右側在原區間裡只會遇到比代表更大的值，因此代表算出的最大區間包含原區間。乘積隨合法擴張增加，所以取這些區間的最大值就能得到最優解。

### 等值邊界 dry run

對 `[1, 3, 3]`，兩趟都要替每個位置求邊界，最後用同一個位置的左右邊界相減取和。

| 位置 | 左掃結果 | 右掃結果 | 算到的區間 |
|---|---|---|---|
| 第一個 `3`，`i = 1` | 被 `1` 擋住，`L = 1` | 被第二個 `3` 擋住，`R = 2` | `[1, 2)`，只有第一個 `3` |
| 第二個 `3`，`i = 2` | 跨過第一個 `3` 後被 `1` 擋住，`L = 1` | 右側到陣列末端，`R = 3` | `[1, 3)`，包含兩個 `3` |

`[3, 3]` 由第二個 `3` 代表，乘積為 `3 × 6 = 18`。本題取最大值，兩側都跨過等值也能得到同一個最大值。

### 完整例子

用 `[2, 4, 3, 5, 1]` 逐一固定最小值。

| 最小值 | 區間 | Min-product |
|---:|---|---:|
| 2 | `[2, 4, 3, 5]` | 28 |
| 4 | `[4]` | 16 |
| 3 | `[4, 3, 5]` | 36 |
| 5 | `[5]` | 25 |
| 1 | `[2, 4, 3, 5, 1]` | 15 |

## Complexity Analysis

- **Time O(N)**。建 prefix sum 和計算每個位置的乘積各掃一趟。左右兩趟裡，每個索引各入棧一次，最多出棧一次。
- **Space O(N)**。Prefix sum、邊界陣列和兩個棧各需要至多線性空間。

## Solution Code

```cpp
class Solution {
public:
    int maxSumMinProduct(vector<int>& nums) {
        // prefix sum
        int n = nums.size();
        vector<long long> prefix(n + 1, 0);
        for (int i = 1; i <= n; i++) {
            prefix[i] = prefix[i - 1] + nums[i - 1];
        }
        long long res = 0;
        // [left, right)
        vector<pair<int, int>> info(n);
        stack<int> left, right;
        for (int i = 0; i < n; i++) {
            // allow duplicate on the left hand side
            // [1, 3, 3], i = 2, i = 1 will be popped
            while (!left.empty() && nums[i] <= nums[left.top()]) {
                left.pop();
            }
            // valid left boundary
            info[i].first = left.empty() ? 0 : left.top()+1;
            left.push(i);
        }
        for (int i = n - 1; i >= 0; i--) {
            // does not allow duplicate on the right hand side
            // [1, 3, 3], i = 0, the right boundary is 3
            while (!right.empty() && nums[i] < nums[right.top()]) {
                right.pop();
            }
            // valid right boundary
            info[i].second = right.empty() ? n : right.top();
            right.push(i);
        }
        for (int i = 0; i < n; i++) {
            // [  1,2,3,2]
            // [0,1,3,6,8]
            long long min_prod =
                (prefix[info[i].second] - prefix[info[i].first]) * nums[i];
            res = max(min_prod, res);
        }
        return res % static_cast<long long>(1e9 + 7);
    }
};
```

## Pitfalls

- **先定義 `prefix[k]` 是前 `k` 個元素的和。** 整段 `[0, n)` 的和是 `prefix[n] - prefix[0]`，所以半開區間的右界用 `right.top()`，棧空時用 `n`。
- **端點和公式要成對。** 若把右界存成最後一個合法索引 `right.top() - 1`，棧空時存 `n - 1`，求和公式就要用 `prefix[R + 1] - prefix[L]`。
- **先取最大值，再取模。** Prefix sum 和乘積用 `long long`，保留原始乘積的大小順序。

## Related Problems

- [[84] Largest Rectangle in Histogram](largest_rectangle_in_histogram.md) — 同樣固定極值後求最寬合法區間，矩形高度乘的是寬度。
- [[907] Sum of Subarray Minimums](sum_of_subarray_minimums.md) — 同樣用兩側不同的比較條件，把含有多個等值最小值的區間交給其中一個位置。
