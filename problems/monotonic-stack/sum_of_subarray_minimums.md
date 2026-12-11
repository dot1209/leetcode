# [907] Sum of Subarray Minimums
**Pattern:** [Monotonic Stack](../../patterns/monotonic-stack.md)
**Complexity:** Time O(n), Space O(n)
**Link:** https://leetcode.com/problems/sum-of-subarray-minimums/

## Trigger Signals

- 要加總所有子陣列的最小值，可以改成按元素計算貢獻，先數每個位置被選為最小值的次數。
- 固定位置 `i` 後，合法的起點和終點取決於兩側最近的邊界，適合用 monotonic stack 查詢。

## Core Insight

把每個子陣列分給其中**最右邊的最小值**。固定 `i`，令 `L` 是左邊最近且值 `< arr[i]` 的索引，`R` 是右邊最近且值 `<= arr[i]` 的索引。缺少邊界時分別視為 `-1` 和 `n`。

合法起點落在 `(L, i]`，共有 `i - L` 種。合法終點落在 `[i, R)`，共有 `R - i` 種。每個起點都能配上每個終點，所以 `i` 的貢獻是 `arr[i] * (i - L) * (R - i)`。

兩趟各找一側邊界。左掃 pop 掉值 `>= arr[i]` 的索引，右掃 pop 掉值 `> arr[i]` 的索引。清完之後，`top()` 若存在，就是掃描方向上最近且符合條件的邊界。接著 push `i`，左側 stack 從底到頂嚴格遞增，右側則允許相等。這個順序是選定 pop 條件後自然形成的。

## Why It's Correct

被 pop 的索引可以永久丟掉。左掃時，新的索引更近，值也小於或等於被 pop 的值。往後如果被 pop 的索引夠小、能當左邊界，新的索引也符合條件，而且會先被遇到。右掃同理，新的索引更近，值嚴格更小。清完候選後，留下的棧頂就是最近的合法邊界。

對任意子陣列，取最右邊的最小值 `i`。這段在 `i` 左側沒有更小的值，在 `i` 右側沒有小於或等於它的值，因此兩端都在 `i` 的合法範圍內。其他同值的位置往右會被相等的值擋住，所以整段恰好算一次。例如 `[2, 2]` 的整段只由右邊的 `2` 計入。

## Complexity Analysis

- **Time O(n)**。左右各掃一次，每個索引在各自的 stack 最多 push 一次、pop 一次。最後加總再走一次。
- **Space O(n)**。兩個 stack 各自最多存 `n` 個索引，`res` 存每個位置的貢獻。

## Solution Code

```cpp
class Solution {
public:
    int sumSubarrayMins(vector<int>& arr) {
        // contribution[i] = nums[i] * left[i] * right[i]
        int MOD = 1e9 + 7;
        int n = arr.size();
        stack<int> left, right;
        vector<long long> res(n, 0);
        for (int i = 0; i < n; i++) {
            // 1, 3, 5, 2
            // i = 3: top will be 0
            // [2], [5, 2], [3, 5, 2] -> 3-0=3
            while (!left.empty() && arr[i] <= arr[left.top()]) {
                left.pop();
            }
            if (left.empty()) {
                res[i] = arr[i] * (i + 1);
            } else {
                res[i] = arr[i] * (i - left.top());
            }
            left.push(i);
        }
        for (int i = n - 1; i >= 0; i--) {
            while (!right.empty() && arr[i] < arr[right.top()]) {
                right.pop();
            }
            // 2, 5, 1, 3
            // i = 1, top = 2
            // [5] -> 1
            if (right.empty()) {
                res[i] *= (n - i);
            } else {
                res[i] *= (right.top() - i);
            }
            right.push(i);
        }

        long long s = 0;
        for (int i = 0; i < n; i++) {
            s += res[i];
            s %= MOD;
        }
        return s;
    }
};
```

## Pitfalls

- **先 pop 再讀 `top()`。** 左掃 `[1, 3, 5, 2]` 的 `2` 時，先彈掉 `5` 和 `3`，才會找到 index `0` 的 `1`。排除這個邊界後，起點有 `3 - 0 = 3` 種。
- **先分清楚端點選法和貢獻。** 左掃已經把 `arr[i]` 乘進 `res[i]`，右掃只乘終點的選法數。例如 `[2, 5, 1, 3]` 的 `5` 在右側遇到 index `2` 的 `1`，終點只剩 index `1`，所以右側乘 `1`。
- **等值的處理要一邊能跨、另一邊要停。** 兩側都跨等值會重複計入。兩側都停會漏掉含多個最小值的子陣列。
- **完整貢獻要用 `long long`。** 本題的 `arr[i]` 和左側選法數各自最多是 `30000`，所以左掃的兩因子乘積仍在 `int` 範圍內。右掃再乘終點選法數時，使用 `long long` 的 `res[i]` 進行乘法。

## Related Problems

- [[84] Largest Rectangle in Histogram](largest_rectangle_in_histogram.md) — 同樣查左右最近的較小值，兩個邊界用來算矩形寬度。
