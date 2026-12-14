# [992] Subarrays with K Different Integers
**Pattern:** [Sliding Window](../../patterns/sliding-window.md)
**Complexity:** Time O(N) expected, Space O(K)
**Link:** https://leetcode.com/problems/subarrays-with-k-different-integers/

## Trigger Signals

題目要數恰好包含 `K` 種不同整數的連續區間。我的起點是固定右端點 `r`，問「這次加入 `r`，可以形成多少個 subarray？」接著要找的是同一個 `r` 對應的所有合法左端點。

## Core Insight

固定 `r` 後，左端點往右移只會移除元素，不同元素數只會持平或下降。對「至多 `K` 種」來說，只要找到最早合法的 `l`，`l` 到 `r` 的每個位置都可以當起點，這輪就加 `r - l + 1`。

「恰好 `K`」可以拆成 `atMost(K) - atMost(K - 1)`。先算至多 `K` 種的所有區間，再扣掉至多 `K - 1` 種的那一批。

## Why It's Correct

`mp` 保存目前視窗 `[l, r]` 的正頻率。每次加入 `nums[r]` 後，只要種類超過上限就縮左端。已淘汰的起點在 `r` 右移後仍然超標，因為加入元素只會讓種類數持平或增加。縮完時，`l` 就是最早能滿足上限的起點。

對每個 `r`，`[l, r]` 裡的每個位置對應一個以 `r` 結尾的合法區間。每段只在自己的右端點那一輪計數。至多 `K - 1` 種的區間都包含在至多 `K` 種的集合裡，兩個計數相減後恰好留下 `K` 種。

### Dry run

用 `[1, 2, 1, 3, 4]`、`K = 3`。前面三輪都只有一到兩種，差值為 `0`。

| 右端點 `r` | 至多三種的起點 | 至多兩種的起點 | 恰好三種的起點 |
|---:|---|---|---|
| `3` | `0..3` | `2..3` | `0`、`1`（加 `2`） |
| `4` | `2..4` | `3..4` | `2`（加 `1`） |

`r = 4` 時，起點 `0`、`1` 都會把 `2` 包進來並形成四種，所以兩個起點都已被上限三種的視窗淘汰。這一輪的恰好三種區間只有 `[2,4]`。總數是 `3`。

## Complexity Analysis

- **Time O(N) expected**。每趟 `l`、`r` 都只往右移，各最多走 `N` 步。Hash map 的更新與刪除平均為常數時間，兩趟合計仍是線性。
- **Space O(K)**。每趟的 map 在擴窗後最多暫存 `K + 1` 種，縮窗後回到上限內。兩趟各自使用自己的 map。

## Solution Code

### 兩趟 `atMost`（原始 AC 版本）

```cpp
class Solution {
public:
    int subarraysWithKDistinct(vector<int>& nums, int k) {
        // excat k: atmost k - atmost k-1
        return atmost(nums, k) - atmost(nums, k-1);
    }
private:
    int atmost(vector<int>& nums, int k) {
        int res = 0;
        unordered_map<int, int> mp;
        int l = 0;
        for (int r = 0; r < nums.size(); r++) {
            mp[nums[r]]++;
            while (l <= r && mp.size() > k) {
                if (--mp[nums[l]] == 0) {
                    mp.erase(nums[l]);
                }
                l++;
            }
            res += (r-l+1);
        }
        return res;
    }
};
```

### 單視窗計數（補充）

用 `extra` 保存可以移掉的重複前綴長度，直接計算恰好 `K` 種的起點數。

```cpp
class Solution {
public:
    int subarraysWithKDistinct(vector<int>& nums, int k) {
        unordered_map<int, int> freq;
        const int n = static_cast<int>(nums.size());
        int l = 0;
        int extra = 0;
        int res = 0;

        for (int r = 0; r < n; ++r) {
            ++freq[nums[r]];

            if (static_cast<int>(freq.size()) > k) {
                // The previous trimmed window starts with a unique value.
                freq.erase(nums[l]);
                ++l;
                extra = 0;
            }

            if (static_cast<int>(freq.size()) == k) {
                while (freq[nums[l]] > 1) {
                    --freq[nums[l]];
                    ++l;
                    ++extra;
                }
                res += extra + 1;
            }
        }

        return res;
    }
};
```

## Alternatives / Optimization

單視窗在湊齊 `K` 種後，會一直移掉仍有其他副本的左端元素，讓 `l` 到達最晚合法起點。已移掉的 `extra` 個起點同樣合法，所以本輪加 `extra + 1`。

如果新元素使種類變成 `K + 1`，之前記下的起點都超標，`extra` 歸零。上一輪已將左端的重複元素縮完，而加入的又是新種類，此時 `nums[l]` 在視窗中只出現一次，移除它就能回到 `K` 種。這個寫法同樣是平均 O(N) 時間、O(K) 空間。

## Pitfalls

- **本輪貢獻是 `r - l + 1`**。包含頭尾的區間 `[l, r]` 有這麼多合法起點。`atMost(0)` 縮完會有 `l = r + 1`，正好貢獻 `0`。早期寫成 `r - l` 仍然 AC，因為兩趟都少算 `N` 而互相抵消。單獨驗證 `atMost([1], 0)` 可以抓出這個錯誤。
- **頻率降到零就刪除 key**。`mp.size()` 需要等於視窗中仍出現的種類數。`--mp[nums[l]]` 取得更新後的頻率。
- **相減的界線要與 helper 定義一致**。`atMost(K + 1) - atMost(K)` 留下的是恰好 `K + 1` 種。採用嚴格小於時，才會用 `lessThan(K + 1) - lessThan(K)` 求恰好 `K` 種。

## Side Notes

- `unordered_map::operator[]` 遇到缺少的 key 會插入一筆值為 `0` 的項目。縮窗移除的是目前視窗內的元素，因此扣頻率之前 key 已存在。
- 原始程式和 `.size()` 比較時會出現 signed／unsigned 警告。本題比較的索引與上限都非負。可以在符合輸入大小限制時先把 `.size()` 明確轉成 `int`，使比較兩側型別一致。

## Related Problems

- [[1358] Number of Substrings Containing All Three Characters](number_of_substrings_containing_all_three.md) — 同樣固定右端點計數。裝齊必要字元時，合法起點是前綴。
- [2444] Count Subarrays With Fixed Bounds — 同樣以右端點計數，左端點同時受最近越界位置與兩個界限值的最近位置限制。
- [930] Binary Subarrays With Sum — 將「恰好指定總和」拆成兩個至多的計數，單調性來自元素非負。
