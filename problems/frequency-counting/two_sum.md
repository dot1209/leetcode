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

## Follow-ups

### 計算所有符合目標和的索引配對（2026-12-30）

取消唯一解保證，回傳滿足 `j < i` 且 `nums[j] + nums[i] == target` 的索引配對數。相同數值出現在不同位置時分開計算。

處理索引 `i` 前，`mp[x]` 等於先前需要 `x` 才能湊成目標和的索引數。這一輪查 `nums[i]`，一次算完右端點為 `i` 的配對。每組配對只有一個右端點，因此恰好計入一次。查完後無論有沒有命中，都要把當前元素當作未來的左端點，將它需要的補數次數加一。

#### 我的 C++17 修正版

```cpp
class Solution {
public:
    int countPairs(vector<int>& nums, int target) {
		unordered_map<int, int> mp;
		int res = 0;
		for (int i = 0; i < nums.size(); i++) {
			auto it = mp.find(nums[i]);
			if (it != mp.end()) {
				res += it->second;
			}
			mp[target - nums[i]]++;
		}
        return res;
    }
};
```

每輪一次查詢、一次更新，平均時間 O(n)，最壞時間 O(n²)，額外空間 O(n)。沿用原題長度上限 10,000，配對數至多 49,995,000，32 位元有號整數足夠。

#### 初版為什麼會通過全相同的測資？

當目標是 `6`，讀到 `3` 時查的鍵和要更新的鍵都是 `3`，所以 `[3,3,3,3]` 遮住了更新錯誤。換成 `2` 和 `4` 就能分辨。

| 輸入（目標 6） | 初版 | 修正版 | 原因 |
|---|---:|---:|---|
| `[2,2,4,4]` | 3 | 4 | 第二次 `insert({4,1})` 沒有累加，後續又加錯鍵。 |
| `[2,4,2]` | 1 | 2 | 中間的 `4` 命中後漏記了它在等 `2`。 |
| `[2,4,4]` | 3 | 2 | 命中時遞增 `it->second`，讓下一個 `4` 多算一組。 |

<details>
<summary>初版原始程式（有誤，保留供對照）</summary>

```cpp
class Solution {
public:
    int countPairs(vector<int>& nums, int target) {
		unordered_map<int, int> mp;
		int res = 0;
		for (int i = 0; i < nums.size(); i++) {
			auto it = mp.find(nums[i]);
			if (it != mp.end()) {
				res += it->second;
				it->second++;
			}
			else {
				mp.insert({target - nums[i], 1});
			}
		}
        return res;
    }
};
```

</details>

#### 驗證

- 自行推導使用頻率，手跑 `[3,3,3,3]` 得 6 組、`[2,2,4,4,3,3]` 得 5 組。初版手跑曾把預期的更新當成程式的實際行為，經反例提示後自行修正。
- 面試官以 C++17 和 UBSan 執行修正版。12 組指定測試通過。窮舉長度 2 到 7、元素 −2 到 2、目標 −4 到 4，全部 878,850 組結果與暴力法相同。
- 本次追問為 Minor Hint，L4 Borderline。僅確認本地測試通過，未回報平台 AC。原題狀態不變。

## Related Problems

- [[128] Longest Consecutive Sequence](longest_consecutive_sequence.md) — 只查某個值是否出現時，集合就足夠。這題還需要回傳原始索引。
