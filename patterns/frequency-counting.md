# Frequency Counting

Frequency counting 的核心動作只有一個：**先掃一遍把每個元素出現幾次記下來，再從這張計數表推出答案**。它的價值在於把「問某個元素出現幾次 / 某種組合能湊幾組 / 兩堆東西組成是否一樣」這類問題，從「每次都重新數」壓成「數一次、之後 O(1) 查表」。一旦計數表建好，答案通常只是對表做一次簡單的彙整——取 min、比對兩張表是否相等、找第一個次數為 1 的位置等等。

最常見的具體形式是 **bottleneck min**：要用手上的字元拼出某個目標字（如 `balloon`），每個目標字母需要的份數不同（`l`、`o` 各要 2 份），那麼能拼出的組數 = `min(擁有量 / 需要量)`——卡在「最稀缺的那個字母」上，所以叫 bottleneck。

計數表的載體有兩種選擇：值域固定且小（如只有小寫字母 26 個）就用**固定陣列** `int freq[26]`，O(1) 空間又快取友善；值域大或不連續（任意整數、字串 key）才用 **hash map**。

## When to Use
- 問題只關心**每個元素出現幾次**，不關心它們的順序或位置 → 順序資訊可以直接丟掉
- 要判斷兩個集合「組成是否相同」（anagram）、或一堆字元「能否湊出 / 湊幾組」目標
- 訊號詞：`how many times`、`can construct / form`、`anagram`、`maximum number of "<word>"`、`first unique`、`appears more than ...`
- 只在乎「有**幾種**不同的值」而非哪個值 → 退化成 **count distinct**：用 presence set / bitset 標記出現過的元素，再數 key 的個數（如 [2357]）
- 值域有限（小寫字母、ASCII、固定範圍整數）特別適合——用陣列當計數表就好
- **bottleneck 形式的訊號**：要用一袋字元重複拼出某個固定 pattern，且 pattern 內字母有重複 → 答案是 `min(have / need)`

## Typical Complexity
**Time:** O(n + k) — 建表掃過全部 n 個元素是 O(n)；之後從計數表推答案是掃過值域 / distinct key 的數量 k（字母表就是常數 26）。所以實務上幾乎都是 **O(n)**，因為 k 要嘛是常數、要嘛 ≤ n。
**Space:** O(k) — 計數表的大小由**值域**決定，不是輸入長度：固定字母表是 O(1)（26 格與 n 無關），任意 key 的 hash map 最壞是 O(n)（全部不重複）。

關鍵理解：時間花在「建表」那一遍線性掃描上，推答案那步通常是對固定大小的表做彙整、不隨 n 增長。想知道是 O(1) 還是 O(n) 空間，看的是 **key 的值域**而不是元素個數。

## Template Code
```cpp
// 1. Count occurrences into a fixed-size table (small known alphabet).
int freq[26] = {0};
for (char c : s) freq[c - 'a']++;

// 2. Derive the answer from the table. Examples:
//    - bottleneck: how many full copies of a target word can we build?
//      answer = min over required letters of (freq[letter] / need[letter])
//    - anagram check: compare two freq tables for equality
//    - first unique: scan for the first element whose count == 1
```

## Pitfalls
- **bottleneck 要先除以「需要的份數」再取 min。** 目標字裡重複出現的字母（`balloon` 的 `l`、`o` 各 2 個）必須用 `freq / 2` 再進 `min`，忘了除就會高估能拼的組數。
- **選錯計數表載體。** 值域固定且小就用陣列（快、省、無 hash 開銷）；只有在 key 是任意整數 / 字串時才用 hash map。反過來對 26 個字母開 `unordered_map` 是浪費。
- **整數除法是有意的，不是 bug。** `freq / need` 用整除正是要「湊不滿一組就不算」，這正確；別誤把它改成浮點。
- **大陣列開在 stack 上的風險。** 值域很大時（如 `int freq[100001]`）固定陣列會吃掉不少 stack 空間，必要時改 `static` / `vector` / heap。

---

## Problems

### [[1] Two Sum](../problems/frequency-counting/two_sum.md)
**Complexity:** Average Time O(n), Worst-case Time O(n²), Space O(n)
- **Trigger:** 找到一組和為目標值的相異索引，避免每次都重新搜尋另一個元素。
- **Insight:** 找一組時，把「還需要的值」映射到一個先前索引。[計算全部配對](../problems/frequency-counting/two_sum.md#follow-ups)時改存次數，先查當前值，每輪都要累加補數的次數。
- **Pitfall:** 唯一解仍可有重複鍵。`insert` 保留最早索引，先查再存避免同一索引配到自己。

### [[36] Valid Sudoku](../problems/frequency-counting/valid_sudoku.md)
**Complexity:** Time O(N²), Space O(N²)（推廣至 N × N 棋盤）
- **Trigger:** 在不同 Row、Column、Block 檢查固定值域內的重複數字。
- **Insight:** 三張出現表以分組 ID 與數值 Index 查詢；由座標直接算 Block ID，遍歷不受宮格順序限制。
- **Pitfall:** 跨 Block 的 Row、Column 狀態不可重置；字元值應映射至零基 Index。

### [[49] Group Anagrams](../problems/frequency-counting/group_anagrams.md)
**Complexity:** Average Time O(nL), Space O(nL)（原始字串最長長度為 L）
- **Trigger:** 將內容字母及次數相同、順序不同的原始字串分組。
- **Insight:** 固定 `a-z` 順序，把每個非零字母與 Count 編成無歧義的 Key，使用 Hash Map 聚合原始字串。
- **Pitfall:** Encoding 不可直接拼接裸數字；`unordered_map` 的 String Key Hashing 與儲存副本都要算入分析；單題 AC 尚不代表 Pattern Verified。

### [[128] Longest Consecutive Sequence](../problems/frequency-counting/longest_consecutive_sequence.md)
**Complexity:** Average Time O(n), Worst-case Time O(n²), Space O(m)（m 為不同元素數）
- **Trigger:** 數值必須連續，輸入順序與重複次數不影響答案。
- **Insight:** 用 Hash Set 記錄是否出現。只從缺少 `x + 1` 的值往下找，每段只走一次。
- **Pitfall:** 第二輪若掃原陣列，重複的起點會讓同一段被多次搜尋。掃集合才能保證恰好 `2m` 次查詢。

### [[242] Valid Anagram](../problems/frequency-counting/valid_anagram.md)
**Complexity:** Time O(n+m), Space O(1)（固定字母表；不計輸入副本）
- **Trigger:** 字元可任意重排，判斷兩個字串是否具有相同的字元及出現次數。
- **Insight:** 用單一 26 格頻率差值表，分別累加與累減，最後確認全部為零。
- **Pitfall:** 必須比較次數而非僅比較字元是否出現，也不要忽略負的差值。

### [[347] Top K Frequent Elements](../problems/frequency-counting/top_k_frequent_elements.md)
**Complexity:** Average Time O(n), Worst-case Time O(nm), Space O(n)（m 為不同元素數）
- **Trigger:** 找出最高頻率的 K 個元素；頻率為有界整數。
- **Insight:** 利用 Array Index 隱含排序，將元素放入對應頻率的 Bucket，倒序掃描直到收集滿 K 個。
- **Pitfall:** Bucket 大小由最大頻率決定而非 K；相同頻率可有多個元素，並需考量 Hash Collision 的最壞成本。

### [[1189] Maximum Number of Balloons](../problems/frequency-counting/max_number_of_balloons.md)
**Complexity:** Time O(n), Space O(1)
- **Trigger:** 用 `text` 裡的字元重複拼 `balloon`，問最多拼幾個 → 經典 bottleneck min
- **Insight:** 數出每個字母擁有量，答案 = `min(freq[c] / need[c])`，卡在最稀缺的字母；`l`、`o` 需要 2 份所以要先除以 2
- **Pitfall:** `l`、`o` 忘了除以 2 會高估；`b`、`a`、`n` 的 `/1` 是 no-op（可省，留著無害）

### [[2357] Make Array Zero by Subtracting Equal Amounts](../problems/frequency-counting/make_array_zero.md)
**Complexity:** Time O(n), Space O(1)（bitset 解；原本的 sort 解是 O(n log n)）
- **Trigger:** 只在乎有幾種不同的非零值、不在乎順序 → count distinct
- **Insight:** 每次操作剛好消掉「一種」最小的非零值，所以答案 = 相異非零值的個數；用 set / bitset 直接數 distinct 即可
- **Pitfall:** 0 不算一次操作要排除；答案跟「數值大小」無關只跟「有幾種」有關；值域小（0..100）時 bitset 最優（O(n)/O(1) 又不動原陣列）

### [[3517] Smallest Palindromic Rearrangement I](../problems/frequency-counting/smallest_palindrome.md)
**Complexity:** Time O(n), Space O(n)
- **Trigger:** 回文重排成字典序最小 → 只在乎每個字母有幾個 → 建 freq 表推結構
- **Insight:** 每字母取一半、`a→z` 升序排成前半段（字典序最小），奇數字母放正中間，後半段鏡射；回文保證頂多一個奇數字母
- **Pitfall:** `reserve` 只改 capacity 不改 size（要用 index 寫先 `resize`）；space 是 O(n) 不是 O(1)（`half`/`rev` 隨 n 成長）；SSO 是 library 技巧、非 compiler optimization
