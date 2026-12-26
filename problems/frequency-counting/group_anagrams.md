# [49] Group Anagrams
**Pattern:** [Frequency Counting](../../patterns/frequency-counting.md)
**Complexity:** Average Time O(nL), Space O(nL)
**Link:** https://leetcode.com/problems/group-anagrams/

## Trigger Signals

題目要求將所有互為 Anagram 的原始字串分組；只關心每個字母出現次數，不關心排列順序。設 n 為字串數量，L 為最長字串長度。

## Core Insight

### 我的推導過程

1. Brute Force：先為每個字串建立 26 個字母頻率，再讓未分組的 `i` 與所有 `j>i` 比較，使用 Visited 避免重複分組。時間 O(nL + 26n²)，輔助空間 O(n)（不含輸出）。
2. 另一個優化構想：每個字串先排序成 Signature，保留原始字串與 Signature 的對應，再依 Signature 排序並掃描相鄰相同 Key。時間 O(nL log L + nL log n)。
3. 最後選定 **Frequency + Hash Map**：Key 是字母頻率的無歧義 Encoding，Value 是同組原始字串的 `vector<string>`。
4. 一開始考慮用逗號分隔頻率，後來自行改成依字母順序的 **字母 + 次數**（只編非零字母），例如 `eat`、`tea`、`ate` 都編成 `a1e1t1`，`tan` 編成 `a1n1t1`。

### Dry Run

掃描 `["eat","tea","tan","ate"]`：遇到 `ate` 之前，
- `a1e1t1 → ["eat","tea"]`
- `a1n1t1 → ["tan"]`

`ate` Encoding 為 `a1e1t1`，加入既有的第一組，最後回傳兩個 Group（順序不限）。

## Why It's Correct

每個字串按固定 `a` 到 `z` 的順序輸出「字母 + 非零頻率」。不同字母不可能被誤辨為同一個字母，而每個 Count 後接下一個字母或字串結尾，故數字沒有切分歧義。兩個字串產生相同 Key，當且僅當它們每個字母的計數都相同。Hash Map 以 Key 聚合，恰好把 Anagram 分在一起；未改動任何原始字串。

## Complexity Analysis

- 計算 Frequency：每個字串 O(L)，全部 O(nL)。
- Encode：掃描固定 26 個字母；總 Key 長度也受 26 個 Count 的十進位位數限制。本題每個字串最多 100 字元，因此 Encoding 與 String Hashing 在題目限制下為有界成本。
- Hash Map 查找平均視為常數次 Bucket 操作，但對 String Key Hash 本身仍需掃描 Key；最壞 Collision 情況不保證平均複雜度。
- 最後複製 `mp` 的全部 Value 到 `res`，依所有字串總長計 O(nL)。
- **平均時間：O(nL)**（在固定 26 字母及本題長度限制下）。
- **額外空間：O(nL)**：`mp` 保存字串及 Key，`res` 保存輸出副本；即使不計輸出，`mp` 仍是 O(nL)。

## Solution Code

### 我的 C++17 原始 AC Code（保持不變）

```cpp
class Solution {
public:
    vector<vector<string>> groupAnagrams(vector<string>& strs) {
        unordered_map<string, vector<string>> mp;
        for (const auto& str: strs) {
            vector<int> freq(26, 0);
            for (int i = 0; i < str.size(); i++) {
                freq[str[i]-'a']++;
            }
            auto encode = [](const vector<int>& freq) -> string{
                string res;
                for (int i = 0; i < 26; i++) {
                    if (freq[i] != 0) {
                        res += static_cast<char>('a' + i);
                        res += to_string(freq[i]);
                    }
                }
                return res;
            };
            mp[encode(freq)].push_back(str);
        }
        vector<vector<string>> res;
        for (const auto& [k, v]: mp) {
            res.push_back(v);
        }
        return res;
    }
};
```

## Alternatives / Optimization

- **Sort + Group：** 排序每個字串產生 Key，再排序所有 `(Key, Original String)`，相鄰同 Key 分為同組。
- **固定長度 Signature：** 使用 `array<int,26>` 作 Frequency Key，搭配自訂 Hash 或明確分隔的數字串，亦可避免歧義。
- **少做一次複製：** 最後從 `mp` 將 Value 移動到結果（需要可修改的 Map Iteration），減少額外 String Copy，但面試原始程式不更動。

## Pitfalls

- **Key Collision（表示法歧義）：** 直接串 `[1,11]` 與 `[11,1]` 都可能成 `111`；帶固定字母標籤或分隔符即可避免。
- **空字串：** Frequency 全零，Key 會是空字串，仍可正常分組。
- **重複字串：** 每個位置都各自推入 Value，不會漏掉重複輸入。
- **保留原字串：** 使用 Sorting Key 時不可遺失原始 String。
- **L4 評估：** 使用者獨立提出 Frequency/Hash 與 Sort/Grouping，後續經詢問修正 Key 和 Value 設計；字元 `'a'+i` 的 `std::string` 建構語法有輕微協助。回報 AC，具備平均 Complexity 分析；尚未完整提供本人實際 Code 的邊界 Dry Run，因此記錄 **Minor Hint / AC，Pattern 尚未 Verified**。

## Related Problems

- [[242] Valid Anagram](valid_anagram.md) — 用相同的字母頻率模型判斷兩字串是否為 Anagram。
- [[347] Top K Frequent Elements](top_k_frequent_elements.md) — 同樣需要先 Count，再決定後續資料組織方式。
