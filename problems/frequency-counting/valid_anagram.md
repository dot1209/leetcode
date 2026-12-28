# [242] Valid Anagram
**Pattern:** [Frequency Counting](../../patterns/frequency-counting.md)
**Complexity:** Time O(n+m), Space O(1)（固定字母表；不計傳值輸入副本）
**Link:** https://leetcode.com/problems/valid-anagram/

## Trigger Signals

給定兩個字串，判斷是否存在一種重排方法將 `s` 排成 `t`。兩個字串都只包含小寫英文字母。

## Core Insight

既然可以重排，the sequence is not related to its order，所以只需檢查兩個字串是否具有相同的 Character Frequency。

我使用長度 26 的 Array 計數，以 `c - 'a'` 直接取得零基 Index。掃描 `s` 時加一，掃描 `t` 時減一。最後檢查是否每個頻率差都等於 0，不需要保留兩張表，也不需要排序。

## Why It's Correct

`freq[i]` 是第 i 個字母在 `s` 與 `t` 的出現次數差。每個差值都是 0，當且僅當兩個字串的字元 Multiset 相同，因此可以透過重排互相得到。若有任一差值不為 0，則無法重排成相同字串。

## Complexity Analysis

令 n、m 為兩個字串的長度。

- 掃描兩個字串及 26 格頻率表：最壞時間 O(n+m+26) = O(n+m)。
- 固定字母表的額外計數空間 O(26) = O(1)。
- 原始介面使用 `string s, string t` 傳值；若呼叫時複製左值字串，另有 O(n+m) 的輸入副本空間及複製時間。演算法本身不需要這些副本。

## Solution Code

### 我的 C++17 原始 Code（保持不變）

```cpp
class Solution {
public:
    bool isAnagram(string s, string t) {
        vector<int> freq(26, 0);
        for (auto c: s) {
            freq[c-'a']++;
        }
        for (auto c: t) {
            freq[c-'a']--;
        }
        for (int i = 0; i < 26; i++) {
            if (freq[i] != 0) {
                return false;
            }
        }
        return true;
    }
};
```

## Alternatives / Optimization

- 兩個字串若長度不同，可直接回傳 false，提前省去不必要的掃描；原始 Code 即使沒有此判斷也正確。
- 若介面可自行設計，使用 `const string&` 可避免左值參數的拷貝。
- Sort + Compare：將兩個字串排序後比較是否相同。這個方法易於理解，但時間需要 O(n log n + m log m)；在本題固定字母表的情況下不如計數法。

## Pitfalls

- 只檢查是否出現、不檢查出現次數，無法區分 `aab` 與 `abb`。
- 頻率差可能是負數，例如 `s="z", t="zz"` 會得到 `freq[25] = -1`，應使用可表示負數的型別。
- 直接索引的前提是字元值域已知且為小寫英文字母。

### 面試驗證

- 自行提出忽略順序、比較字元頻率、長度 26 的 Array 及 `c-'a'` 的直接索引。時間、空間分析正確。
- 自行完成一張差值表的 C++17 實作。短 Dry Run `aab`、`abb` 時指出頻率不相等；完成 Code 後獨立手跑 `aaz`、`zaa`，結果全零、true，以及 `z`、`zz`，z 的差值為 -1、false。
- 面試官使用原始 Code 進行 C++17 編譯、6 組指定案例及 20,000 組隨機字串與排序 Oracle 對照，全部通過。
- **Independent / Verified；L4 Quality：Strong（僅本題）。** 使用者確認以前解過本題，本次未看題解、無演算法提示且獨立完成推導、實作與驗證，符合逐題 Verified。未回報本次平台 AC，僅記本地測試通過；跨題遷移能力仍待額外驗證。

## Follow-ups

若字元不再限制於 26 個小寫英文字母，應依實際字元集合選擇計數方式。較大或稀疏的值域可使用 Hash Map，比較時需區分 Byte、Unicode Code Point 與使用者感知的字元；雜湊成本也不再像固定陣列般保證每次最壞 O(1)。

### 任意 Unicode Code Point（UTF-8）

先假設輸入為合法 UTF-8，以 Code Point 完全相同為比較基準。原本的 `unordered_map<char, int>` 只會數 Byte，而不是完整 Code Point；改用 `unordered_map<string, int>`，將一個 Code Point 的完整 UTF-8 編碼當作 Key。

UTF-8 是變長編碼。第一個 Byte 的前綴決定本次需要取出的長度，後續 Byte 的前綴是 `10xxxxxx`。

| 首 Byte 前綴 | Mask | 比較值 | 長度 |
|---|---|---|---:|
| `0xxxxxxx` | `0x80` | `0x00` | 1 |
| `110xxxxx` | `0xE0` | `0xC0` | 2 |
| `1110xxxx` | `0xF0` | `0xE0` | 3 |
| `11110xxx` | `0xF8` | `0xF0` | 4 |

我想到用 AND + Shift 去除 Don't-care Bits。例如兩個 Byte 的情況為 `((byte & 0b11100000) >> 5) == 0b110`，也可以直接比較 `(byte & 0b11100000) == 0b11000000`，不必 Shift。注意 `0b` 才是二進位常數，`0x` 是十六進位；讀取 Byte 時使用 `unsigned char`。

假設已取得 `len`，就建立長度 `len` 的 String 作為 Key；掃描 `s` 時使用 `freq[s.substr(i, len)]++`，再執行 `i += len`。掃描 `t` 時減一，最後檢查所有頻率差是否為零。

令 N = n + m（輸入 Byte 總數），d 為不同 Code Point 的數量。Key 最多 4 Bytes，擷取及單次 Hash 計算皆是 O(1)。平均時間 O(N)，大量 Hash Collision 時最壞 O(Nd)，上界 O(N²)；額外空間 O(d)（不計輸入副本）。若 d 受固定 Unicode 字元集合限制，則也可將該上限視為常數。若題目需要比較使用者感知的字元或正規化後的等價文字，另須釐清 Grapheme Cluster／Unicode Normalization 的規則，本次不處理。

**面試結果（2026-12-28）：Minor Hint（口述）。** 自行提出 Hash Map、改以 String 為 Key、Bit Mask + Shift、依長度推進及碰撞時 O(N²) 的上界；經 UTF-8 變長編碼與前綴提示後完成推導，未獨立完成整段 C++17 Code 或測試。原題 Independent / Verified 不受影響。

## Related Problems

- [[49] Group Anagrams](group_anagrams.md) — 將相同的頻率表示作為分組 Key。
