# [36] Valid Sudoku
**Pattern:** [Frequency Counting](../../patterns/frequency-counting.md)
**Complexity:** Time O(N²), Space O(N²)（推廣至 N × N 棋盤；原題固定大小為 O(1)）
**Link:** https://leetcode.com/problems/valid-sudoku/

## Trigger Signals

判斷目前盤面是否合法，只檢查已填數字，不必求得完整數獨解。每個 Row、Column、Block 內的數字都不得重複；數字值域固定為 1 至 9。

## Core Insight

### 我的推導

1. 最直覺的做法是分別檢查每個 Row、Column、Block，用長度為 9 的陣列記錄數字是否出現過。
2. 我自行將三次掃描合併。以左到右、上到下拜訪九個 Block 的起點 `(0,0)、(0,3)、(0,6)、(3,0)…(6,6)`，每個起點再跑一個 3 × 3 迴圈。每看到一格，同時檢查它所在的 Row、Column、Block。
3. Row 和 Column 的狀態跨 Block 共用，不能在切換 Block 時重置。使用三個 9 × 9 的紀錄陣列，第一維為分組 ID，第二維為數值 Index。
4. 利用座標直接取得 Block ID：`3 * (r / 3) + c / 3`。

### 關鍵簡化：Block ID 與遍歷順序無關

回顧以前的解題紀錄後，我發現兩層迴圈也可以。**重點是 Block ID 已經算得出來，就不用按照 Block 內的順序走。**

只要各格能直接由座標取得所屬的 Row、Column、Block，便可用一般的 Row-major Traversal 掃描 81 格，無須為了檢查 Block 特意使用四層迴圈。原始 AC Code 的四層迴圈仍然正確。

## Why It's Correct

掃描任意已填格 `(r,c)` 前，三張表各自記錄先前已拜訪格子在對應 Row、Column、Block 的出現狀態。若數字已存在於任一對應分組，立即回傳 false；否則標記三張表。遍歷順序只會改變哪個重複數字先被拜訪，不改變是否有衝突。每格恰好拜訪一次，故所有已填數字均檢查完畢後回傳 true。

## Complexity Analysis

- 推廣至 N × N 棋盤，假設 N 為完全平方數。四層迴圈總共訪問 N² 個 Cell，每格固定次數查表，最壞時間 O(N²)。
- 三張 N × N 的表，各存 N 個分組的 N 個數字出現狀態，額外空間 O(N²)。
- 原題棋盤與數字範圍固定，嚴格來說時間及空間皆為 O(1)。

## Solution Code

### 我的 C++17 原始 AC Code（保持不變）

```cpp
class Solution {
public:
    bool isValidSudoku(vector<vector<char>>& board) {
        vector<vector<bool>> row(9, vector<bool>(9, false));
        vector<vector<bool>> col(9, vector<bool>(9, false));
        vector<vector<bool>> block(9, vector<bool>(9, false));

        for (int i = 0; i < 9; i += 3) {
            for (int j = 0; j < 9; j += 3) {
                for (int x = 0; x < 3; x++) {
                    for (int y = 0; y < 3; y++) {
                        // current node: i+x, j+y
                        char val = board[i + x][j + y];
                        if (val == '.') { continue; }
                        int cur = val - '0';
                        int block_id = 3 * ((i + x) / 3) + (j + y) / 3;
                        if (row[i + x][cur - 1] || col[j + y][cur - 1] ||
                            block[block_id][cur - 1]) {
                            return false;
                        }
                        row[i + x][cur - 1] = true;
                        col[j + y][cur - 1] = true;
                        block[block_id][cur - 1] = true;
                    }
                }
            }
        }
        return true;
    }
};
```

## Alternatives / Optimization

- **兩層迴圈：** 以 `r`、`c` 掃描所有格子，利用座標計算 Block ID。複雜度與原始解法相同，但控制流程更簡潔。
- **三次獨立掃描：** 我最早提出分別檢查 Row、Column、Block 的解法，每次只需保留當前分組的狀態，可用 O(N) 額外空間，時間仍是 O(N²)。
- **Bitmask：** 固定九種數字時，可用整數的九個 Bit 表示一個分組的出現狀態，減少常數空間。

## Pitfalls

- 字元與陣列 Index 不同，`'9' - '0' = 9`，但長度 9 的表內應用 Index 8，即 `val - '1'` 或 `cur - 1`。
- Block ID 必須先對 Row 做整數除法，再乘以 3；`3 * r / 3` 並不等於 `3 * (r / 3)`。
- 跳過空格 `'.'`，先檢查三張表，再更新；Row、Column 的紀錄不可在每個 Block 重置。

### 面試驗證

- 自行提出固定值域查表、合併掃描、Block 起點遍歷及 Block ID 公式。經提醒處理 Row、Column 跨 Block 狀態、數字與 Index 的差異及運算優先順序。
- 使用者回報平台 AC，完整 C++17 實作正確。推廣複雜度 O(N²) 時間與空間皆自行回答。
- 短 Dry Run：`(0,0)`、`(1,1)` 皆為 5，在 Block 0 發現重複。實作後測跨 Block 同 Row 的兩個 9，正確找出 `(0,4)` 的衝突，但口述時多次仍用數字值而非零基 Index；兩個 9 位於 `(0,0)` 與 `(3,3)` 則正確判為合法。
- **Minor Hint / AC；L4 Quality：Borderline。** 核心推導較 LC347 獨立，索引疏漏出現在口述手跑而非最終程式。曾解過並不構成排除條件；本次仍需索引提示，因此尚未達逐題 Verified，跨題遷移能力也待驗證。

## Follow-ups

- 推廣至 N × N 棋盤（N 為完全平方數），如何由座標計算 Block ID？
- 保持 O(N²) 時間，能否將額外空間從 O(N²) 降為 O(N)？
### Dynamic Sudoku Editor（增量合法性維護）

需求：初始空棋盤，`update(r,c,val)` 支援新增、替換與刪除；`isValid()` 查詢整個棋盤是否合法。允許暫時存在多筆衝突，兩種操作都要求最壞 O(1)，不重新掃描棋盤。

我先想到將三張 Boolean Array 改成 Frequency Array，保留所有出現次數。即使兩個 7 互相衝突，也不一定是後加入的格子要刪除；只需知道對應分組的次數是否大於 1，不必保存衝突位置。最初提議用三張 Hash Map 記錄所有頻率大於 1 的項目，查詢 Map 是否為空；這能提供平均 O(1) 更新，但無法保證 Hash Collision 下的最壞成本。

經提示改用單一整數 `invalid_cnt` 取代 Hash Map，像維護計數器一樣增量更新。它的 Invariant 是三張 Frequency Array 中，值大於 1 的表格項目數，而非互相衝突的格子對數。

| 頻率變化 | invalid_cnt 的變化 |
|---|---|
| 1 → 2 | +1 |
| 2 → 3 | 不變 |
| 3 → 2 | 不變 |
| 2 → 1 | -1 |

**Threshold Crossing：只在合法狀態與不合法狀態之間轉換時更新計數。** 同一對格子可能同時違反 Row 和 Block 規則，因此可貢獻兩個衝突項目；不必去重，因為只關心 `invalid_cnt == 0`。

更新時以兩個獨立的 `if` 統一處理四種轉換（空→數字、數字→空、數字→數字、空→空）：如果舊值不是空，從 Row、Column、Block 各減一次；如果新值不是空，則各加一次。最後將新值寫回 `board[r][c]`，讓下次更新能取得正確的舊狀態。同值替換也會正確地先減再加。

#### 我的 C++17 修正版（原樣保留，非 LeetCode AC）

```cpp
class Sudoku {
public:
    Sudoku(): invalid_cnt(0), row(9, vector<int>(9, 0)), col(9, vector<int>(9, 0)), block(9, vector<int>(9, 0)), board(9, vector<char>(9, '.')) {
    }
    void update(int r, int c, char val) {
        char orig = board[r][c];
        int block_id = 3 * (r/3) + c/3;
        if (orig != '.') {
            int orig_val = orig-'0'-1;
            if (--row[r][orig_val] == 1) {
                invalid_cnt--;
            }
            if (--col[c][orig_val] == 1) {
                invalid_cnt--;
            }
            if (--block[block_id][orig_val] == 1) {
                invalid_cnt--;
            }
        }
        if (val != '.') {
            if (++row[r][val-'0'-1] == 2) {
                invalid_cnt++;
            }
            if (++col[c][val-'0'-1] == 2) {
                invalid_cnt++;
            }
            if (++block[block_id][val-'0'-1] == 2) {
                invalid_cnt++;
            }
        }
        board[r][c] = val;
    }
    bool isValid() {
        return invalid_cnt == 0;
    }
private:
    int invalid_cnt;
    vector<vector<int>> row;
    vector<vector<int>> col;
    vector<vector<int>> block;
    vector<vector<char>> board;
};
```

**複雜度：** `update()` 最多操作六個 Frequency Counter 與一格 Board；`isValid()` 只讀一個整數，兩者最壞時間 O(1)。推廣至 N × N，儲存棋盤與三張 Frequency Array 需 O(N²) 空間。

#### 驗證與回訪

- 手跑依序插入同一 Row、Block 內的三個 7，再刪掉其中兩個，正確的 `invalid_cnt` 序列為 0、2、2、2、0。起初漏掉 Block，之後又在頻率 3 → 2 時誤減衝突計數，經反例修正。
- 初版實作另有四個疏漏：刪除舊值兩次（以及區域變數超出作用域）、沒將新值寫回 Board、字元到零基 Index 越界、`isValid()` 判斷反向。經逐項追問後自行貼出完整修正版。
- 最後獨立手跑 `update(0,0,'9')`、同值更新、`update(0,1,'9')`、`update(0,1,'.')`，正確得到 0、0、2、0。
- 面試官以 C++17 編譯修正版，指定邊界案例與 50,000 次隨機更新、40,500 次清空更新均通過，逐次比對全棋盤掃描的 Oracle。沒有平台提交，不記為 AC。
- **Follow-up：Major Hint／本地測試通過。** 能自行提出 Frequency + Conflict Map，最終標量計數、Threshold Crossing、實作缺漏經引導校正。原題狀態維持 Minor Hint / AC，Verified 不變。

## Related Problems

- [37] Sudoku Solver — 除了判定是否合法，還要搜尋未知格子的可行填法。
- [[49] Group Anagrams](group_anagrams.md) — 固定值域的字元可以直接映射至計數陣列。
