# [347] Top K Frequent Elements
**Pattern:** [Frequency Counting](../../patterns/frequency-counting.md)
**Complexity:** Average Time O(n), Worst-case Time O(nm), Space O(n)
**Link:** https://leetcode.com/problems/top-k-frequent-elements/

## Trigger Signals

只要求頻率最高的 `k` 個不同元素，不需要完整排序。頻率是有上界的正整數，最大不超過輸入長度 `n`。

## Core Insight

### 我的推導

1. 先用 Hash Map 統計各元素出現頻率，再把元素和頻率做成 Pair，依頻率排序取 Top K。
2. 考慮 Heap：只維護大小為 `k` 的候選集合時，應使用 Min-Heap 淘汰目前最低頻者，而非 Max-Heap。另一個有效做法是 Heapify 全部 `m` 個不同元素，再從 Max-Heap Pop `k` 次。
3. 經提示注意到頻率範圍是 `[1,n]`，就能反過來把頻率塞進 Array Index。從 `n` 向下問「有沒有頻率等於這個 Index 的元素」，有就加入結果，收集滿 `k` 個即停止。

**最重要的觀察：利用 Array Index 來 Sorting。** 如果排序依據是有界整數，Index 本身就提供了順序，不需要逐項比較。此題每個頻率可能對應多個不同元素，所以使用 `vector<vector<int>>`，屬於 Bucket Sort；與 Counting Sort 共享利用有限整數值域避免比較排序的核心觀念。

### Dry Run

對 `[4,4,4,2,2,7,7,9]`，`k=3`：

- `bucket[1]={9}`
- `bucket[2]={2,7}`
- `bucket[3]={4}`

從高頻到低頻收集：先加入 4，剩餘 `k=2`；再加入 2、7，兩次遞減後回傳。相同頻率的元素順序不限。

## Why It's Correct

每個不同元素只放入一次 Bucket，其位置恰好是實際出現頻率。倒序掃描時，尚未掃描的 Bucket 頻率不高於已掃描者；同 Bucket 的元素頻率相等。因此收集滿 `k` 個時，已選元素的頻率皆不小於未選元素，符合 Top K 要求。題目保證答案唯一，且無須指定輸出順序。

## Complexity Analysis

令 `n` 為輸入長度，`m` 為不同元素數量。

- Hash Map：平均 O(n)；最壞大量 Collision 時，每次查找或插入可能是 O(m)，故最壞 O(nm)，一般上界 O(n²)。
- 建立 `n+1` 個空 Bucket 與加入 `m` 個不同元素：O(n+m)。
- 倒序掃 Bucket 並收集結果：O(n+k)；內層迴圈累計不超過 `m` 次，不是 O(nm)。
- 額外空間 O(n+m) = O(n)，包括 Bucket Array、其中的元素與 Hash Map（不計輸出仍是 O(n)）。

## Solution Code

### 我的 C++17 原始 AC Code（保持不變）

```cpp
class Solution {
public:
    vector<int> topKFrequent(vector<int>& nums, int k) {
        vector<int> res;
        vector<vector<int>> bucket(nums.size()+1);
        unordered_map<int, int> mp;
        for(int i = 0; i < nums.size(); i++) {
            mp[nums[i]]++;
        }
        for (auto [k, v]: mp) {
            bucket[v].push_back(k);
        }
        for (int j = nums.size(); j > 0; j--) {
            if (bucket[j].size()) {
                for (auto val: bucket[j]) {
                    res.push_back(val);
                    k--;
                    if (k == 0) {
                        return res;
                    }
                }
            }
        }
        return res;
    }
};
```

## Alternatives / Optimization

- **Frequency + Sort：** 對 `m` 個 Pair 排序，平均 O(n+m log m)。
- **全量 Max-Heap：** Heapify 後 Pop `k` 次，平均 O(n+m+k log m)。當 `k=m=n` 時不能保證優於 O(n log n)。
- **大小為 K 的 Min-Heap：** 維護目前最高頻的 `k` 個候選，掃完整個頻率表，平均 O(n+m log(k+1))。不能只計算 O(k log k)，也不能用 Max-Heap 來直接淘汰最低頻候選。
- **值域固定時：** 題設數值範圍為 -10000 到 10000，可改用 offset 計數陣列，避免 Hash Collision，得到確定性的 O(n+R) 時間與 O(n+R) 空間，其中 R=20001。這是可選的取捨，並非原始 AC Code 的錯誤。

## Pitfalls

- Bucket Index 是頻率，不是原始元素值。`[5,5,5,5]` 對應 `bucket[4]={5}`，不是 `bucket[5]`。
- 頻率可能等於 `n`，故 Bucket 容量需要 `n+1`。與 `k` 的上限無關；例如 `k=1` 仍可能有頻率 `n`。
- 每加入一個元素後才遞減 `k`，不是每處理完一個 Bucket 後遞減。
- `for (auto [k, v]: mp)` 內部的 `k` 遮蔽外部參數，但其作用域僅限該迴圈，不影響本題結果；改用 `num`、`freq` 命名會更清楚。
- `unordered_map` 迭代順序不固定，但本題答案不要求排序。

### 面試驗證

- 使用者回報平台 AC，能自行完成完整 C++17。
- 邊界測資 `[5,5,5,5], k=1`：手跑時誤將值當頻率，經提醒修正；能確認第一次遞減後回傳 `{5}`。
- 同頻測資 `[2,2,3,3,4,4,4,5], k=3`：確認掃至 `bucket[2]` 時逐項加入 2、3 並各遞減一次，順序可相反。
- 能在追問 Hash Collision 時自行推導 O(n²) 上界。最初誤判 Heap 選型、遍歷成本與 Bucket 空間，經提示修正。
- **Major Hint / AC；L4 Quality：Borderline。** 核心 Bucket Index 轉換需引導，實作正確；不計 Verified，待陌生有界整數鍵變形獨立驗證。

## Related Problems

- [[49] Group Anagrams](group_anagrams.md) — 同樣先計數，再利用計數結果設計資料組織方式。
- [692] Top K Frequent Words — 額外要求同頻時依字典序比較，Bucket 內需處理 Tie-breaking。
