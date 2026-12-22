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
- **Minor Hint / AC；L4 Quality：Borderline。** 核心推導較 LC347 獨立，索引疏漏出現在口述手跑而非最終程式。使用者亦提到曾解過這題，因此不得當作陌生題的獨立 Verified 證據。

## Follow-ups

- 推廣至 N × N 棋盤（N 為完全平方數），如何由座標計算 Block ID？
- 保持 O(N²) 時間，能否將額外空間從 O(N²) 降為 O(N)？
- 頻繁更新單個 Cell 時，如何增量維護棋盤合法性，並處理刪除與替換操作？

## Related Problems

- [37] Sudoku Solver — 除了判定是否合法，還要搜尋未知格子的可行填法。
- [[49] Group Anagrams](group_anagrams.md) — 固定值域的字元可以直接映射至計數陣列。
