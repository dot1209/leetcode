# Tree

## When to Use

需要在同一層比較多個節點時，可用 BFS 固定本層的範圍。若答案取決於節點在樹中的位置，讓節點和位置資訊一起入隊。

## Typical Complexity

- **Time:** 每個節點只走訪一次，每次處理花常數時間，合計 O(N)。
- **Space:** BFS 佇列最多同時存兩個相鄰層的節點，共 O(W)，其中 W 是單層最多的實際節點數。遞迴 DFS 的呼叫堆疊為 O(H)，其中 H 是樹高。

## Pitfalls

- 每輪先記下本層節點數，避免把剛入隊的孩子當成本層節點。
- 若位置之間可能有空缺，節點數和首尾位置跨度就可能不同。

---

## Problems

### [[662] Maximum Width of Binary Tree](../problems/tree/maximum_width_of_binary_tree.md)
**Complexity:** Time O(N), Space O(W)
- **Trigger:** 計算每層最左與最右節點的跨度，中間的空位也計入。
- **Insight:** 同層所有位置減去相同的基準值，任兩點的距離不變。
- **Pitfall:** 產生下一層的位置時，乘以二仍可能超過 32 位元。
