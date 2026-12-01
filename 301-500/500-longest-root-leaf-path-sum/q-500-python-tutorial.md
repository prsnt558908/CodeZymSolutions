# Maximum Sum of Longest Root-to-Leaf Paths in a Binary Tree in Python

#### Problem Statement
[https://codezym.com/question/500-longest-root-leaf-path-sum](https://codezym.com/question/500-longest-root-leaf-path-sum)

The core idea is simple: the longest root-to-leaf path always ends on the **deepest level** of the tree. So we walk the tree level by level and remember, for every node, the sum of the path from the root to that node. When there are no more levels, the biggest sum on the last level is the answer.

We will start with a simple recursive solution that checks every path, see where it can break, and then improve it into the level by level solution.

## Understanding the Problem

Each string `"value,left,right"` describes one node. A child of `-1` means that child is missing.

Here is the tree from Example 1. Each node is shown as `number (value)`.

```
           0 (3)
          /     \
      1 (-1)    2 (4)
      /    \         \
   3 (2)   4 (6)    5 (-5)
                    /
                 6 (1)
```

It has three root-to-leaf paths:

| Path | Length | Sum |
|---|---|---|
| 0 → 1 → 3 | 3 | 4 |
| 0 → 1 → 4 | 3 | 8 |
| 0 → 2 → 5 → 6 | 4 | 3 |

We pick a path using two rules, in this order:

1. **Length first:** only the longest paths can compete.
2. **Sum second:** among them, return the largest sum.

That is why the answer is `3` and not `8`.

Also note that node `2` has only one child, so it is not a leaf. A path cannot end there.

## Storing the Tree

Splitting each string by `,` gives us three numbers. We keep them in three lists: `value`, `left` and `right`.

The nodes are already numbered from `0` to `n - 1`, so a node number works as a list index. `left[i]` and `right[i]` give the children of node `i` instantly. There is no need to create `TreeNode` objects.

## Solution 1: Check Every Root-to-Leaf Path (DFS)

The most direct idea is to try every root-to-leaf path.

We go down the tree using recursion (DFS, depth first search) and carry two things with us: the length of the path so far and its sum. When we reach a leaf, one full path is ready. We compare it with the best path seen so far using the two rules.

```python
def maxSumOfLongestPath(self, nodes: List[str]) -> int:
    # ... parse nodes into self.value, self.left and self.right ...
    self.best_length = 0  # length of the longest path seen so far
    self.best_sum = 0     # best sum among paths of that length
    self.dfs(0, 1, self.value[0])
    return self.best_sum

# length and total already include "node"
def dfs(self, node, length, total):
    # reached a leaf, so one full root-to-leaf path is ready
    if self.left[node] == -1 and self.right[node] == -1:
        if length > self.best_length:
            # a longer path always wins
            self.best_length = length
            self.best_sum = total
        elif length == self.best_length:
            # same length, keep the bigger sum
            self.best_sum = max(self.best_sum, total)
        return

    for child in (self.left[node], self.right[node]):
        if child != -1:
            self.dfs(child, length + 1, total + self.value[child])
```

Starting `best_sum` at `0` is safe even if every value is negative. The first leaf always has `length > best_length`, so it replaces that `0`.

This visits every node once, so it takes O(n) time.

**The problem: recursion depth.** Each call stays on the call stack until its whole subtree is done. So the recursion goes as deep as the tree.

A tree can be a single chain of 10,000 nodes, which means 10,000 nested calls. Python allows only about 1000 nested calls by default, so this crashes with a `RecursionError`.

We could raise the limit with `sys.setrecursionlimit`, but a cleaner fix is to look at the problem from a different angle and remove the recursion.

## Solution 2: Go Level by Level (BFS)

### Key Observation

The length of a root-to-leaf path is the depth of the leaf where it ends. So the longest paths are exactly the paths that end on the deepest level.

Also, every node on the deepest level is a leaf. If it had a child, that child would be on an even deeper level.

So the problem becomes:

> Find the deepest level of the tree. Among its nodes, return the largest root-to-node sum.

We do not need leaf checks or length comparisons anymore. Going level by level takes care of the length rule for us.

### Path Sum of Every Node

The path sum of a child is the path sum of its parent plus the child's own value:

```
path_sum[child] = path_sum[parent] + value[child]
```

So we fill in `path_sum[child]` at the moment we add the child to the queue. Every node except the root has exactly one parent, so each path sum is set exactly once.

### Why a Queue

A queue is first in, first out. If we add the root, then its children, then their children, the nodes come out in the same order, one level after another. This is called BFS (breadth first search).

We use `deque` from `collections` as the queue. Removing the first item of a normal list with `pop(0)` is slow, because every other item has to move one step left. `popleft()` on a deque takes O(1) time.

At the start of each round, the queue holds exactly one full level. We note its size, take out exactly that many nodes and add their children. Those children make up the next level.

While taking out a level, we track `level_best`, the biggest path sum on that level. It starts at `float("-inf")` because path sums can be negative.

After each level, we copy `level_best` into `answer`. The last value copied belongs to the deepest level, and that is the answer.

### Dry Run (Example 1)

Each path sum comes from the parent. For example, node `5` gets node `2`'s path sum plus its own value: `7 + (-5) = 2`.

| Level | Nodes | Path sums | level_best |
|---|---|---|---|
| 1 | 0 | 3 | 3 |
| 2 | 1, 2 | 2, 7 | 7 |
| 3 | 3, 4, 5 | 4, 8, 2 | 8 |
| 4 | 6 | 3 | 3 |

After level 4 the queue is empty, so the answer is `3`. Level 3 had a bigger sum (`8`), but level 4 is deeper, so it wins.

### Python Code

```python
from collections import deque
from typing import List


class MaximumSumOfLongestRootToLeafPathsInBinaryTree:
    def __init__(self):
        pass

    def maxSumOfLongestPath(self, nodes: List[str]) -> int:
        n = len(nodes)

        # value[i], left[i] and right[i] describe node i
        value = [0] * n
        left = [0] * n
        right = [0] * n
        for i in range(n):
            parts = nodes[i].split(",")
            value[i] = int(parts[0])
            left[i] = int(parts[1])
            right[i] = int(parts[2])

        # path_sum[i] = sum of all values on the path from the root to node i
        path_sum = [0] * n
        path_sum[0] = value[0]

        queue = deque([0])
        answer = 0

        while queue:
            # right now the queue holds exactly one level of the tree
            level_size = len(queue)
            level_best = float("-inf")

            for _ in range(level_size):
                node = queue.popleft()
                level_best = max(level_best, path_sum[node])

                for child in (left[node], right[node]):
                    if child != -1:
                        # path to the child = path to its parent + the child itself
                        path_sum[child] = path_sum[node] + value[child]
                        queue.append(child)

            # overwritten for every level, so at the end it holds the deepest level's best
            answer = level_best

        return answer
```

## Complexity

- **Time:** O(n). Each node is parsed once, added to the queue once and taken out once.
- **Space:** O(n) for the lists and the queue.