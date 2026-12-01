# Maximum Sum of Longest Root-to-Leaf Paths in a Binary Tree in Java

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

Splitting each string by `,` gives us three numbers. We keep them in three `int` arrays: `value`, `left` and `right`.

The nodes are already numbered from `0` to `n - 1`, so a node number works as an array index. `left[i]` and `right[i]` give the children of node `i` instantly. There is no need to create `TreeNode` objects.

## Solution 1: Check Every Root-to-Leaf Path (DFS)

The most direct idea is to try every root-to-leaf path.

We go down the tree using recursion (DFS, depth first search) and carry two things with us: the length of the path so far and its sum. When we reach a leaf, one full path is ready. We compare it with the best path seen so far using the two rules.

```java
int[] value, left, right;   // filled from nodes
int bestLength = 0;         // length of the longest path seen so far
int bestSum = 0;            // best sum among paths of that length

public int maxSumOfLongestPath(List<String> nodes) {
    // ... fill value, left and right from nodes ...
    dfs(0, 1, value[0]);
    return bestSum;
}

// length and sum already include "node"
void dfs(int node, int length, int sum) {
    // reached a leaf, so one full root-to-leaf path is ready
    if (left[node] == -1 && right[node] == -1) {
        if (length > bestLength) {
            // a longer path always wins
            bestLength = length;
            bestSum = sum;
        } else if (length == bestLength) {
            // same length, keep the bigger sum
            bestSum = Math.max(bestSum, sum);
        }
        return;
    }
    for (int child : new int[]{left[node], right[node]}) {
        if (child != -1) {
            dfs(child, length + 1, sum + value[child]);
        }
    }
}
```

Starting `bestSum` at `0` is safe even if every value is negative. The first leaf always has `length > bestLength`, so it replaces that `0`.

This visits every node once, so it takes O(n) time.

**The problem: recursion depth.** Each call stays on the call stack until its whole subtree is done. So the recursion goes as deep as the tree.

A tree can be a single chain of 10,000 nodes, which means 10,000 nested calls. On a machine with a small stack size, this throws a `StackOverflowError`.

Let us look at the problem from a different angle and remove the recursion.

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
pathSum[child] = pathSum[parent] + value[child]
```

So we fill in `pathSum[child]` at the moment we add the child to the queue. Every node except the root has exactly one parent, so each path sum is set exactly once.

An `int` is enough here. The biggest possible sum is 10,000 × 100,000 = 1,000,000,000, which fits in an `int`.

### Why a Queue

A queue is first in, first out. If we add the root, then its children, then their children, the nodes come out in the same order, one level after another. This is called BFS (breadth first search).

At the start of each round, the queue holds exactly one full level. We note its size, take out exactly that many nodes and add their children. Those children make up the next level.

While taking out a level, we track `levelBest`, the biggest path sum on that level. It starts at `Integer.MIN_VALUE` because path sums can be negative.

After each level, we copy `levelBest` into `answer`. The last value copied belongs to the deepest level, and that is the answer.

### Dry Run (Example 1)

Each path sum comes from the parent. For example, node `5` gets node `2`'s path sum plus its own value: `7 + (-5) = 2`.

| Level | Nodes | Path sums | levelBest |
|---|---|---|---|
| 1 | 0 | 3 | 3 |
| 2 | 1, 2 | 2, 7 | 7 |
| 3 | 3, 4, 5 | 4, 8, 2 | 8 |
| 4 | 6 | 3 | 3 |

After level 4 the queue is empty, so the answer is `3`. Level 3 had a bigger sum (`8`), but level 4 is deeper, so it wins.

### Java Code

```java
import java.util.LinkedList;
import java.util.List;
import java.util.Queue;

public class MaximumSumOfLongestRootToLeafPathsInBinaryTree {
    public MaximumSumOfLongestRootToLeafPathsInBinaryTree() {
    }

    public int maxSumOfLongestPath(List<String> nodes) {
        int n = nodes.size();

        // value[i], left[i] and right[i] describe node i
        int[] value = new int[n];
        int[] left = new int[n];
        int[] right = new int[n];
        for (int i = 0; i < n; i++) {
            String[] parts = nodes.get(i).split(",");
            value[i] = Integer.parseInt(parts[0]);
            left[i] = Integer.parseInt(parts[1]);
            right[i] = Integer.parseInt(parts[2]);
        }

        // pathSum[i] = sum of all values on the path from the root to node i
        int[] pathSum = new int[n];
        pathSum[0] = value[0];

        Queue<Integer> queue = new LinkedList<>();
        queue.add(0);
        int answer = 0;

        while (!queue.isEmpty()) {
            // right now the queue holds exactly one level of the tree
            int levelSize = queue.size();
            int levelBest = Integer.MIN_VALUE;

            for (int i = 0; i < levelSize; i++) {
                int node = queue.poll();
                levelBest = Math.max(levelBest, pathSum[node]);

                for (int child : new int[]{left[node], right[node]}) {
                    if (child != -1) {
                        // path to the child = path to its parent + the child itself
                        pathSum[child] = pathSum[node] + value[child];
                        queue.add(child);
                    }
                }
            }

            // overwritten for every level, so at the end it holds the deepest level's best
            answer = levelBest;
        }
        return answer;
    }
}
```

## Complexity

- **Time:** O(n). Each node is parsed once, added to the queue once and taken out once.
- **Space:** O(n) for the arrays and the queue.