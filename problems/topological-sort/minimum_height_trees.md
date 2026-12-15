# [310] Minimum Height Trees
**Pattern:** [Topological Sort](../../patterns/topological-sort.md) — Kahn 式分層移除葉節點
**Complexity:** Time O(V), Space O(V)
**Link:** https://leetcode.com/problems/minimum-height-trees/

## Trigger Signals

給一棵無向樹，選哪幾個 root 可以讓最遠的節點離 root 最近？題目要回傳所有最佳 root。若每個點都當一次 root 跑 DFS，單次 O(V)，共 O(V²)。

## Core Insight

**整輪移除所有 leaf 後，每個留下來的 root 高度都恰好減 1，所以最佳 root 不變。** 借用 Kahn 的做法，用 degree 找出下一輪的葉節點。無向樹沒有指定的父子方向，判斷條件是只剩一個鄰居。

## Why It's Correct

### 先排除 leaf，再比較剩下的 root

1. **超過兩個點時，leaf 不可能是最佳 root。** 以葉節點 u 為根，樹高 H 至少為 2。把根移到唯一的鄰居 v，到 u 的距離變成 1，到其餘各點的距離都少 1。新樹高為 `max(1, H - 1) = H - 1`。
2. **固定任一留下來的 root。** 原本深度 H 的點全部是 leaf，這輪都被移除，所以新樹高至多 H − 1。任取一個最深節點，它的 parent 仍在，深度仍為 H − 1，所以新樹高恰好是 H − 1。
3. 每輪排除的點都不會是答案，其餘候選人的高度差保持不變。剩一點時它是唯一的根，剩兩點時兩者當根的高度都是 1。這也證明了答案最多兩個。

### 為什麼需要兩個計數？

以六個點依序相連的樹為例。

| 時機 | Queue 內的節點 | 本輪要移除的數量 | 剩餘節點數 n |
|---|---|---:|---:|
| 初始化 | 0、5 | 2 | 6 |
| 第一輪後 | 1、4 | 2 | 4 |
| 第二輪後 | 2、3 | 停止 | 2 |

若寫成 `while (q.size() > 2)`，連第一輪都不會執行，直接回傳兩端。反過來，三個點依序相連時，若只移除 0 就停在剩兩點，會把同輪尚未移除的 2 也當成答案。先固定本輪的 `nodes = q.size()`，處理完這批才檢查 `n`。

## Complexity Analysis

- **Time O(V + E) = O(V)**。每個點最多入隊、出隊一次。內層 `for (auto neighbor: graph[node])` 掃的是該點的鄰接表。每條無向邊在兩端各存一次，所有掃描加起來最多 2E 次。樹有 E = V − 1 條邊。
- **Space O(V + E) = O(V)**。鄰接表用了 V 個串列與 2E 筆鄰居，degree 和 Queue 各為 O(V)。星狀樹一開始就有 V − 1 個 leaf。

## Solution Code

### 寫法一 — Leaf Trimming（我的 AC 版）

```cpp
class Solution {
public:
    vector<int> findMinHeightTrees(int n, vector<vector<int>>& edges) {
        vector<int> degree(n, 0);
        vector<vector<int>> graph(n);
        for (int i = 0; i < n-1; i++) {
            degree[edges[i][0]]++;
            degree[edges[i][1]]++;
            graph[edges[i][0]].push_back(edges[i][1]);
            graph[edges[i][1]].push_back(edges[i][0]);
        }
        queue<int> q;
        for (int i = 0; i < n; i++) {
            // trick: handle n=1, a single node
            if (degree[i] <= 1) {
                q.push(i);
            }
        }
        while (n > 2) {
            int nodes = q.size();
            for (int i = 0; i < nodes; i++) {
                int node = q.front();
                q.pop();
                degree[node]--;
                // neighbors
                for (auto neighbor: graph[node]) {
                    if (--degree[neighbor] == 1) {
                        q.push(neighbor);
                    }
                }
            }
            n -= nodes;
        }
        vector<int> res;
        while (q.size()) {
            res.push_back(q.front());
            q.pop();
        }
        return res;
    }
};
```

### 寫法二 — Tree Diameter（補充解法）

第一次 BFS 找任意最遠點 X。第二次從 X 出發找最遠點 Y，沿著第二次的 parent 從 Y 回推到 X。兩次遍歷加上回推，時間和空間都是 O(V)。

```cpp
class Solution {
public:
    vector<int> findMinHeightTrees(int n, vector<vector<int>>& edges) {
        vector<vector<int>> graph(n);
        for (const auto& edge : edges) {
            graph[edge[0]].push_back(edge[1]);
            graph[edge[1]].push_back(edge[0]);
        }

        vector<int> parent(n);
        auto farthest = [&](int start) {
            queue<int> q;
            q.push(start);
            parent[start] = -1;
            int last = start;
            while (!q.empty()) {
                last = q.front();
                q.pop();
                for (int v : graph[last]) {
                    if (v == parent[last]) continue;
                    parent[v] = last;
                    q.push(v);
                }
            }
            return last;
        };

        int x = farthest(0);
        int y = farthest(x);
        vector<int> path;
        for (int u = y; u != -1; u = parent[u]) {
            path.push_back(u);
        }
        int mid = path.size() / 2;
        if (path.size() % 2 == 1) return {path[mid]};
        return {path[mid - 1], path[mid]};
    }
};
```

## Alternatives / Optimization

### 「往中心的另一側走」是什麼意思？

固定一條直徑 AB，長度 D 以邊數計。M 是路徑的幾何中點，D 為奇數時 M 在一條邊的正中央。

```mermaid
graph LR
    A((A)) --- P((P)) --- M((M)) --- Q((Q)) --- B((B))
    P --- S((S))
    Q --- X((X))
    style M fill:#b9e7d1,color:#143326
```

想像在 M 把樹切開。A、B 分屬不同區域，S 最多和其中一端在同一區，所以 **S 到 A、B 至少有一條路徑經過 M**。若 S 就是 M，兩條都符合。圖中 S 到 A 只要 2 步，走到 B 必經 M，共 2 + 2 = 4 步。X 也距離 S 四步，第一次 BFS 可能選到 X。

### 為什麼並列最遠點可以任選？

1. 所有點到 M 的距離都至多 D/2。若某點更遠，從它經 M 接到另一側的直徑端點，就能走出超過 D 的簡單路徑，與直徑定義矛盾。
2. 從 S 到任意點 v，最短距離至多為 `dist(S, M) + dist(M, v)`。上一步把這個上界限制在 `dist(S, M) + D/2`，而另一側的端點恰好達到上界。
3. 因此任何並列最遠點 X 都滿足 `dist(X, M) = D/2`。若更近，就會輸給另一側的端點。再從 X 出發，最遠距離是 `D/2 + D/2 = D`，所以第二次 BFS 一定找到一條直徑。

同一個推論也給出 **樹高 = 根到 M 的距離 + D/2**。選離 M 最近的節點就能得到最小樹高。直徑有 D 條邊、D + 1 個節點，回推時看的是節點數，奇數取中間一個，偶數取中間兩個。

## Pitfalls

- 初始化用 `degree[i] <= 1` 涵蓋單點樹。更新鄰居只在 `--degree[neighbor] == 1` 時入隊。星狀樹的中心可能在同一輪從 2 降到 1 再降到 0，用 `<= 1` 會重複入隊。
- `degree[node]--` 可以省略。原版已移除的點可能被鄰居再次扣到負數，留下的唯一中心也可能是 0。是否處理完畢不能靠 `degree == 0` 判斷。演算法只依賴鄰居第一次降到 1 的時機。
- 回傳的是根的編號。若另求最小樹高，剩一點時等於移除輪數，剩兩點時要再加 1。

## Related Problems

- [[210] Course Schedule II](course_schedule_ii.md) — 同樣靠 degree 的變化決定入隊時機，有向圖的課程要等 indegree 歸零才能修。
- [543] Diameter of Binary Tree — 從左右子樹高度合併出經過每個節點的最長路徑。
