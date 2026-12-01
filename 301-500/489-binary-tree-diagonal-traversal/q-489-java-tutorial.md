# Binary Tree Diagonal Traversal in Java

#### Problem Statement
[https://codezym.com/question/489-binary-tree-diagonal-traversal](https://codezym.com/question/489-binary-tree-diagonal-traversal)

Every node gets a diagonal number. The root is on diagonal `0`, a right child keeps its parent's number, and a left child gets its parent's number plus one.

The core idea: visit the nodes in **preorder** and drop each node into a **bucket** for its diagonal. Preorder is exactly the order the problem wants inside a diagonal, so every bucket fills up in the right order on its own. Reading bucket `0`, then bucket `1`, and so on gives the answer.

We will write this with recursion first, then replace the recursion with our own stack so that very deep trees don't crash. Finally, we will see a shorter solution that walks each diagonal as chains of right children, using a queue.

## Understanding Diagonals

Here is the tree from Example 1:

```
          7
        /   \
       3     15
        \      \
         6      20
        /      /  \
       4     18    25
```

- Diagonal `0`: `7, 15, 20, 25`, the root and its chain of right children
- Diagonal `1`: `3, 6, 18`
- Diagonal `2`: `4`

**Watch out:** inside a diagonal, the order is preorder, not top to bottom. In Example 2, the node with value `5` is higher in the tree than the node with value `1`. But `1` is in the root's left subtree, so preorder visits it first. A level by level (BFS) walk would put `5` first and give the wrong answer.

## Reading the Input

Each node comes as a string `"value,leftIndex,rightIndex"`. We split every string once and keep the parts in three arrays:

- `values[i]`: value of node `i`
- `left[i]`: index of the left child of node `i`, or `-1`
- `right[i]`: index of the right child of node `i`, or `-1`

Node indexes go from `0` to `n - 1`, so plain arrays give direct access to any node. There is no need to build node objects.

```java
// turns every "value,leftIndex,rightIndex" string into the three arrays
void readTree(List<String> tree) {
    int n = tree.size();
    values = new int[n];
    left = new int[n];
    right = new int[n];
    for (int i = 0; i < n; i++) {
        String[] parts = tree.get(i).split(",");
        values[i] = Integer.parseInt(parts[0].trim());
        left[i] = Integer.parseInt(parts[1].trim());
        right[i] = Integer.parseInt(parts[2].trim());
    }
}
```

## Solution 1: Recursive Preorder with Buckets

We keep one bucket (a list) per diagonal. `buckets.get(d)` holds the values of diagonal `d`.

Diagonal numbers start at `0` and have no gaps, so a list of lists is enough. We don't need a map.

```java
List<List<Integer>> buckets = new ArrayList<>();

void preorder(int node, int diagonal) {
    if (node == -1) {
        return;
    }
    // the first node of a new diagonal opens a new bucket
    if (diagonal == buckets.size()) {
        buckets.add(new ArrayList<>());
    }
    buckets.get(diagonal).add(values[node]);

    preorder(left[node], diagonal + 1); // left child: next diagonal
    preorder(right[node], diagonal);    // right child: same diagonal
}
```

We call `preorder(0, 0)` and then join the buckets in order.

**How do we spot a new diagonal?** A parent is always visited before its children, and a child's diagonal is at most one more than its parent's. So a diagonal we have not seen yet is always the next number, `buckets.size()`.

**The problem:** a tree with `100,000` nodes can be one long line, for example when every node has only a left child. The recursion then goes `100,000` calls deep. That is more than Java's default call stack can hold, so the program can crash with a `StackOverflowError`.

## Solution 2: Iterative Preorder with a Stack

We do the exact same preorder, but with our own stack instead of recursion.

- Pop a node and add its value to its diagonal's bucket.
- Push its right child first, then its left child. The left child ends up on top, so it is visited first. That is preorder: node, left subtree, right subtree.

The stack only stores node indexes. So we keep each node's diagonal in an array `diagonal[]`, and fill it in when we push a child: the right child gets the same diagonal, the left child gets one more.

### Java Code

```java
import java.util.*;

public class BinaryTreeDiagonalTraversal {
    // values[i], left[i] and right[i] describe node i
    int[] values;
    int[] left;
    int[] right;

    public BinaryTreeDiagonalTraversal() {
    }

    public List<Integer> diagonalTraversal(List<String> tree) {
        readTree(tree);

        // buckets.get(d) holds the values of diagonal d, in preorder order
        List<List<Integer>> buckets = new ArrayList<>();

        // diagonal[i] is the diagonal number of node i
        int[] diagonal = new int[values.length];

        // our own stack instead of recursion, so deep trees can't overflow
        Deque<Integer> stack = new ArrayDeque<>();
        stack.push(0);

        while (!stack.isEmpty()) {
            int node = stack.pop();
            int d = diagonal[node];

            // the first node of a new diagonal opens a new bucket
            if (d == buckets.size()) {
                buckets.add(new ArrayList<>());
            }
            buckets.get(d).add(values[node]);

            // push right first, so the left child is popped first (preorder)
            if (right[node] != -1) {
                diagonal[right[node]] = d;
                stack.push(right[node]);
            }
            if (left[node] != -1) {
                diagonal[left[node]] = d + 1;
                stack.push(left[node]);
            }
        }

        // diagonal 0 first, then diagonal 1, and so on
        List<Integer> result = new ArrayList<>();
        for (List<Integer> bucket : buckets) {
            result.addAll(bucket);
        }
        return result;
    }

    // turns every "value,leftIndex,rightIndex" string into the three arrays
    void readTree(List<String> tree) {
        int n = tree.size();
        values = new int[n];
        left = new int[n];
        right = new int[n];
        for (int i = 0; i < n; i++) {
            String[] parts = tree.get(i).split(",");
            values[i] = Integer.parseInt(parts[0].trim());
            left[i] = Integer.parseInt(parts[1].trim());
            right[i] = Integer.parseInt(parts[2].trim());
        }
    }
}
```

### Complexity

- **Time:** `O(n)`, every node is pushed and popped once.
- **Space:** `O(n)` for the arrays, the stack and the buckets.

## Solution 3: Right Chains with a Queue

Look at diagonal `0` again: `7, 15, 20, 25`. It is the root, then its right child, then that node's right child, and so on. Every diagonal is made of such **right chains**, and every chain except the root's starts at a left child.

So we can skip the buckets and build the answer directly:

- Keep a queue of chain starts. Begin with the root.
- Take a start out of the queue and walk down its right chain, adding each value to the answer.
- When a node on the chain has a left child, that child starts a chain on the next diagonal. Add it to the queue.

A queue is first in, first out. All chains of one diagonal enter the queue before any chain of the next diagonal, so the diagonals come out in order.

**Why is the order inside a diagonal still preorder?**

1. Preorder visits a node before its right child, so each chain is already in preorder order.
2. Each chain lives inside the subtree of its first node, and these subtrees never overlap for two chains of the same diagonal. Preorder finishes one subtree before it moves to the next, so two chains never get mixed.
3. In preorder, a left child comes right after its parent. We add chain starts in the same order we visit their parents on the previous diagonal. So if the previous diagonal was in preorder order, the new chains are in preorder order too.

Diagonal `0` is a single chain, so it starts out right. Points 1 to 3 then carry this to every next diagonal.

Here is Example 2, the tricky one:

| Queue (front first) | Chain walked | Left children added |
|---|---|---|
| `8` | `8, 12` | `3, 5` |
| `3, 5` | `3, 9, 1` | `7` |
| `5, 7` | `5` | `2` |
| `7, 2` | `7` | none |
| `2` | `2` | none |

The answer is `[8, 12, 3, 9, 1, 5, 7, 2]`, with `1` before `5` as expected.

### Java Code

```java
import java.util.*;

public class BinaryTreeDiagonalTraversal {
    // values[i], left[i] and right[i] describe node i
    int[] values;
    int[] left;
    int[] right;

    public BinaryTreeDiagonalTraversal() {
    }

    public List<Integer> diagonalTraversal(List<String> tree) {
        readTree(tree);
        List<Integer> result = new ArrayList<>();

        // first node of every right chain we still have to walk
        Queue<Integer> queue = new ArrayDeque<>();
        queue.add(0);

        while (!queue.isEmpty()) {
            int node = queue.poll();

            // walk down the right chain, all of its nodes share one diagonal
            while (node != -1) {
                result.add(values[node]);

                // a left child starts a new chain on the next diagonal
                if (left[node] != -1) {
                    queue.add(left[node]);
                }
                node = right[node];
            }
        }
        return result;
    }

    // turns every "value,leftIndex,rightIndex" string into the three arrays
    void readTree(List<String> tree) {
        int n = tree.size();
        values = new int[n];
        left = new int[n];
        right = new int[n];
        for (int i = 0; i < n; i++) {
            String[] parts = tree.get(i).split(",");
            values[i] = Integer.parseInt(parts[0].trim());
            left[i] = Integer.parseInt(parts[1].trim());
            right[i] = Integer.parseInt(parts[2].trim());
        }
    }
}
```

### Complexity

- **Time:** `O(n)`, every node is added to the answer once.
- **Space:** `O(n)` for the arrays and the queue.