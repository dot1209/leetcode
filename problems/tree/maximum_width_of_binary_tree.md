# [662] Maximum Width of Binary Tree
**Pattern:** [Tree](../../patterns/tree.md)
**Complexity:** Time O(N), Space O(W)
**Link:** https://leetcode.com/problems/maximum-width-of-binary-tree/

## Trigger Signals

### 寬度怎麼算

每層找最左、最右的非空節點，端點可以有孩子。用完整二元樹的欄位算 `right - left + 1`，中間的空位也算。只有 root 時寬度是 1。同一層有三個節點時，[A, B, C, null] 寬度是 3，[A, B, null, C] 寬度是 4。

## Core Insight

### 我的 AC 解法：BFS + 每層相對編號

用兩個 queue 同步保存節點和編號。每輪先記下當層節點數和第一個編號 base，只處理這一層。每個節點先算 `x = index - base`，再用 `2*x` 和 `2*x+1` 把存在的左、右孩子放進 queue。原本的 AC 版逐層維護 min、max。因為左孩子先入隊，每層開始時也可以直接用 queue 的頭尾算寬度。

## Complexity Analysis

每個節點各入隊、出隊一次，共 O(N) 時間。Queue 至多同時存放兩個相鄰層的節點，空間為 O(W)，其中 W 是單層最多的實際節點數。

## Solution Code

以下是同一解法的單 queue 寫法。

```cpp
class Solution {
public:
    int widthOfBinaryTree(TreeNode* root) {
        if (!root) return 0;

        std::queue<std::pair<TreeNode*, long long>> nodes;
        nodes.emplace(root, 0LL);
        long long best = 0;
        while (!nodes.empty()) {
            const auto count = nodes.size();
            const long long base = nodes.front().second;
            best = std::max(best, nodes.back().second - base + 1);
            for (std::size_t i = 0; i < count; ++i) {
                auto [node, index] = nodes.front();
                nodes.pop();
                const long long x = index - base;
                if (node->left) nodes.emplace(node->left, 2 * x);
                if (node->right) nodes.emplace(node->right, 2 * x + 1);
            }
        }
        return static_cast<int>(best);
    }
};
```

## Pitfalls

### 這次漏掉的兩種 overflow

1. **深度讓絕對編號指數成長。** 單邊鏈每層寬度只有 1，仍能讓絕對編號超出 64 位元。每層減去同一個 base 會保留任兩點的距離。對下一層也成立，因為孩子的編號從 `2*i+b` 變成 `2*(i-base)+b`，每個孩子都平移了相同的 `2*base`。
2. **正規化後，乘法仍可能超過 int。** 例如某層兩端是 0、2^30，寬度 2^30+1 合法。如果只有右端節點有一個左孩子，下一層寬度只有 1，但入隊前已經算了 2^31。原題保證寬度最多 2^31−1，所以 x 最多 2^31−2，孩子的編號最多 2^32−3。queue、base、參與乘法的 index 用 long long 就足夠。

## Follow-ups

### DFS 追問

Stack 存 `(node, depth, index)`，先推右再推左。第一次到某個 depth 時保存該層的 base。每次抵達就算 x = index − base[depth]，用 x+1 更新全域答案，再從 x 算孩子的編號。每層第一個節點的**輸入編號**可能是 1（例如 root 只有右孩子），減完 base 才是 0。

同深度任取左右兩點，它們在最近共同祖先處分到左右子樹。DFS 先走完整個左子樹，因此左點先到。這解釋了為何可以即時更新答案，省下每層的 max array。

| 原題兩種走訪 | 時間 | 完美二元樹的額外空間 | 單邊鏈的額外空間 |
|---|---|---|---|
| BFS | O(N) | O(N) | O(1) |
| Iterative DFS + base array | O(N) | O(log N) | O(N) |

一般情況 BFS 使用 O(W) 空間，W 是單層最多的實際節點數。DFS 使用 O(H)，H 是樹高。單邊鏈的 iterative DFS stack 最多只有一個元素，base array 仍要保存 H 層。

### 拿掉答案的 32-bit 保證

從 root 一路往左、另一路往右，各走 63 條邊，只用 127 個節點。深度 63 的兩端相距 2^63−1，寬度 2^63 已超過 signed 64-bit。要精確回傳可用 Boost.Multiprecision 的 cpp_int 存編號和寬度，回傳大數或十進位字串。所需運算是左移一位、加一、減法及比較。走訪仍只處理每個節點一次，但大數運算的成本會隨位數增加。

固定 K 個子位置時也可沿用此證明：孩子槽位 b 從 0 到 K−1，編號為 K*x+b。同層父節點平移 base，所有孩子就一起平移 K*base。

## Related Problems

- [102] Binary Tree Level Order Traversal — 同樣先記錄本層節點數，分層處理實際存在的節點。
