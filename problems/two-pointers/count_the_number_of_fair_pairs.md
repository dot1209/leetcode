# [2563] Count the Number of Fair Pairs
**Pattern:** [Two Pointers](../../patterns/two-pointers.md)
**Complexity:** Time O(n log n), Space O(log n) typical with std::sort
**Link:** https://leetcode.com/problems/count-the-number-of-fair-pairs/

## Trigger Signals

要數有幾組索引滿足 `i < j` 且 `lower <= nums[i] + nums[j] <= upper`。不同位置即使值相同，也要分開算。暴力解要檢查 `n(n-1)/2` 組，當 `n = 100000` 時接近 50 億組。

我的起點是「排序之後用 Two Pointers 來看」。卡住的地方是兩端相加已經合法時，移動哪一端才不會漏掉其他組合？

## Core Insight

### 從兩端相加，推到可以一次算整批

1. **排序後，想到 Two Pointers。** 固定左端 `l`，右端往左移，兩數和只會變小或持平。
2. **看出兩個界限卡在哪裡。** 用 `[1, 2, 3, 4]`、範圍 `[4, 6]`。若只算完 `1 + 4` 就移動，`l++` 會漏掉 `1 + 3`，`r--` 會漏掉 `2 + 4`。
3. **問哪一個條件無法保證。** 固定 `1`，依序配 `4、3、2` 得到 `5、4、3`。三個和都符合上界，最後一個卻跌破下界。只知道兩端合法，還無法一次算進內側所有配對。
4. **先移除下界。** 定義 `F(t)` 為和不超過 `t` 的配對數。若最大的候選 `nums[l] + nums[r] <= t`，那麼 `j` 從 `l+1` 到 `r` 都能用，這一輪加 `r-l`。
5. **扣掉放寬後多算的部分。** 和是整數，低於下界等同於至多 `lower-1`。答案是 **`F(upper) - F(lower-1)`**。當上下界都等於 `k`，同一式子也能數恰好等於 `k` 的配對。

### 寫 code 前的短 dry run

只挑容易多算一個的位置。排序後 `[0, 1, 4, 4, 5, 7]`，令 `t = 6`。起初 `0 + 7 > 6`，所以 `r` 從 5 退到 4。此時 `0 + 5 <= 6`，左端的 `0` 可以配 `1、4、4、5`，共 `4 - 0 = 4` 組。兩個 `4` 都要算，`0` 自己不能算。

## Why It's Correct

### 排序會改變 index，為什麼答案相同？

先替每個元素貼上原始索引，即使數值重複也能分辨。排序後，同一對元素仍然存在，當中位置較小的放前面就能滿足 `i < j`。交換順序不影響加總，每對元素都能對回唯一的原始配對，因此合法配對數不變。

### 怎麼知道沒有漏算或重算？

每輪開始時，還沒處理的配對恰好是 `l <= i < j <= r`。其餘配對都已判定，合法的各計入一次。

| 當前判斷 | 這一輪能確定什麼 | 下一步 |
|---|---|---|
| `nums[l] + nums[r] > t` | 連最小的候選左端都太大，剩餘以 `r` 為右端的配對全不合法。 | `r--` |
| `nums[l] + nums[r] <= t` | 連最大的候選右端都合法，剩餘以 `l` 為左端的配對全都已算完。 | 加 `r-l`，再 `l++` |

每輪恰好移除剛處理完的一整批。當 `l == r`，剩下的位置無法組成配對。最後兩趟相減，和等於 `lower` 或 `upper` 的配對都會保留。

## Complexity Analysis

- 排序一次花 O(n log n)。每次呼叫 `atmost` 時，`r-l` 每輪恰好減少 1，兩趟各花 O(n)，總時間 O(n log n)。
- `atmost` 只存兩個指標和計數，額外空間 O(1)。計入常見 C++ `std::sort` 實作的呼叫堆疊，整體通常為 O(log n)。排序會修改輸入。

## Solution Code

### 我的 C++17 實作

```cpp
class Solution {
public:
    long long countFairPairs(vector<int>& nums, int lower, int upper) {
        sort(nums.begin(), nums.end());
        return atmost(nums, upper) - atmost(nums, lower-1);
    }
private:
    long long atmost(vector<int>& nums, int k) {
        int l = 0, r = nums.size()-1;
        long long cnt = 0;
        while (l < r) {
            if (nums[l] + nums[r] > k) {
                r--;
            }
            else {
                // nums[l] + nums[r] <= k
                // update valid counts
                // increase l because it may break the condition
                // [0,1,4,4,5,7], k=6
                //  l       r
                cnt += r-l;
                l++;
            }
        }
        return cnt;
    }
};
```

## Pitfalls

- **先寫合法索引範圍，再算長度。** [LC 992](../sliding-window/subarrays_with_k_different_integers.md) 固定右端，合法起點是 `[l, r]`，單元素子陣列也有效，所以加 `r-l+1`。這題固定左端，合法右端是 `[l+1, r]`，所以加 `r-l`。
- **為什麼加完要移動左端？** 原始註解提到移動左端可能破壞條件。能安全移動的理由是這個左端的剩餘配對全已計入。例如 `[1, 2, 3]`、`t = 5`，加完兩組若改做 `r--`，下一輪會重算 `1 + 2`。兩輪都滿足 `l < r`。
- **重複值保留。** `[1, 1, 2, 2]`、上下界都為 3 時，有 `2 × 2 = 4` 組。跳過重複值會漏掉不同索引。
- **計數用 64 位元。** 本題兩數和在 `[-2000000000, 2000000000]`，`lower-1` 最小為 `-1000000001`，32 位元有號整數足夠。答案最多 `4999950000`，需要 `long long`。

### 寫完後的驗證

| 輸入 | 閉區間 | `F(upper)` | `F(lower-1)` | 答案 |
|---|---|---:|---:|---:|
| `[0, 1, 7, 4, 4, 5]` | `[3, 6]` | 7 | 1 | 6 |
| `[1, 1, 2, 2]` | `[3, 3]` | 5 | 1 | 4 |
| `[-3, -1, 2]` | `[-4, -1]` | 2 | 0 | 2 |
| `[5]` | `[0, 10]` | 0 | 0 | 0 |

## Follow-ups

### 第 k 小的 pair sum（待續）

沿用 `F(t)`，找出使 `F(t) >= k` 的最小整數 `t`。陣列排序後，搜尋下界為 `nums[0] + nums[1]`，上界為 `nums[n-2] + nums[n-1]`。

對 `[1, 3, 5, 7]`，`F(7) = 2`、`F(8) = 4`、`F(9) = 4`。重複和會讓計數跳過 3。同時，計數等於 4 時，只有最早達到門檻的 8 是第 4 小的和。

**下次從這裡接續。** 先手跑一輪，再自己寫 Binary Search 的邊界更新與停止條件。

## Related Problems

- [[992] Subarrays with K Different Integers](../sliding-window/subarrays_with_k_different_integers.md) — 同樣用兩次「至多」相減，固定的端點和每輪可選的索引範圍不同。
- [[410] Split Array Largest Sum](../binary-search/split_array_largest_sum.md) — 把可行性判斷放進答案空間的二分搜尋。
- [719] Find K-th Smallest Pair Distance — 將兩數和換成距離，重新推導固定門檻時的計數方法。
