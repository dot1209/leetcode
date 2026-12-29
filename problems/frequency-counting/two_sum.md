# [1] Two Sum
**Pattern:** [Frequency Counting](../../patterns/frequency-counting.md)（Hash Map 延伸應用，依補數保存索引）
**Complexity:** Average Time O(n), Worst-case Time O(n²), Space O(n)
**Link:** https://leetcode.com/problems/two-sum/

## Trigger Signals

固定一個索引後，另一個元素的值就確定了。暴力法仍要反覆掃描陣列找它，最壞要檢查 n(n−1)/2 對。

## Core Insight

讀到 `nums[i]` 時，先查先前有誰在等這個值。若沒有人在等，就把 `target - nums[i]` 當作 Key，記下索引 `i`。

## Why It's Correct

查詢前，對每個先前出現過的補數 `k`，表中存的是滿足 `target - nums[j] == k` 的最早索引 `j < i`。初始空表符合這個條件。未命中時，`insert` 新增一筆或保留最早索引，因此下一輪仍成立。

若查到 `nums[i]`，兩數和就是 `target`，而且索引不同。任一合法配對的右端被掃到時，左端所需的值一定已在表中。即使同一個鍵只保留更早的索引，它對應的元素值也相同，仍能回傳一組合法配對。

## Complexity Analysis

每輪一次查詢，最多一次插入。單次操作平均 O(1)，大量雜湊碰撞時最壞 O(n)，整體平均 O(n)、最壞 O(n²)。最多存 n 個鍵，額外空間 O(n)。

## Solution Code

### 我的 C++17 原始 AC Code

```cpp
class Solution {
public:
    vector<int> twoSum(vector<int>& nums, int target) {
        unordered_map<int, int> mp;
        for (int i = 0; i < nums.size(); i++) {
            auto it = mp.find(nums[i]);
            if (it != mp.end()) {
                return {i, it->second};
            }
            mp.insert({target - nums[i], i});
        }
        // unreachable;
        return {-1, -1};
    }
};
```

## Pitfalls

- `[3,3]`、目標 `6` 若先存再查，第一輪就可能回傳同一索引兩次。
- `[2,2,3,3]`、目標 `6` 只有一組解，兩個 `2` 仍會產生相同的鍵 `4`。第二次插入後 `mp.at(4)` 仍是 `0`。若再出現 `4`，就會有兩組解。
- 題目限制下補數落在 `[-2000000000, 2000000000]`，32 位元有號整數足夠。命中時立即回傳，沒有跨插入重用迭代器。

### 驗證

- 2026-12-29 · Minor Hint / AC · L4 Borderline。補數表、複雜度和程式自行完成，重複鍵的論證經反例釐清。
- 實作前手跑 `[3,2,4]`、目標 `6`，結果為 `[2,1]`。中間一輪應查 `2`、存 `4`，口述曾把兩者混淆。
- 本人回報 AC，實作後手跑 `[3,3]`、目標 `6`，先存 `{3,0}`，再回傳 `[1,0]`。
- 面試官另用 C++17 與 UBSan 執行原始程式。8 組指定測試通過。窮舉長度 2 至 7、元素值 −2 至 2、目標 −4 至 4，符合唯一解的 138,577 組輸入全部與暴力法一致。

## Related Problems

- [[128] Longest Consecutive Sequence](longest_consecutive_sequence.md) — 只查某個值是否出現時，集合就足夠。這題還需要回傳原始索引。
