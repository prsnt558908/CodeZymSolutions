# Binary Tree Diagonal Traversal in Python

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

Each node comes as a string `"value,leftIndex,rightIndex"`. We split every string once and keep the parts in three lists:

- `values[i]`: value of node `i`
- `left[i]`: index of the left child of node `i`, or `-1`
- `right[i]`: index of the right child of node `i`, or `-1`

Node indexes go from `0` to `n - 1`, so plain lists give direct access to any node. There is no need to build node objects.

```python
def readTree(self, tree: List[str]) -> None:
    # turns every "value,leftIndex,rightIndex" string into the three lists
    n = len(tree)
    self.values = [0] * n
    self.left = [0] * n
    self.right = [0] * n
    for i in range(n):
        parts = tree[i].split(",")
        self.values[i] = int(parts[0])
        self.left[i] = int(parts[1])
        self.right[i] = int(parts[2])
```

## Solution 1: Recursive Preorder with Buckets

We keep one bucket (a list) per diagonal. `self.buckets[d]` holds the values of diagonal `d`.

Diagonal numbers start at `0` and have no gaps, so a list of lists is enough. We don't need a dictionary.

```python
def preorder(self, node: int, diagonal: int) -> None:
    if node == -1:
        return
    # the first node of a new diagonal opens a new bucket
    if diagonal == len(self.buckets):
        self.buckets.append([])
    self.buckets[diagonal].append(self.values[node])

    self.preorder(self.left[node], diagonal + 1)  # left child: next diagonal
    self.preorder(self.right[node], diagonal)     # right child: same diagonal
```

We call `self.preorder(0, 0)` and then join the buckets in order.

**How do we spot a new diagonal?** A parent is always visited before its children, and a child's diagonal is at most one more than its parent's. So a diagonal we have not seen yet is always the next number, `len(self.buckets)`.

**The problem:** a tree with `100,000` nodes can be one long line, for example when every node has only a left child. The recursion then goes `100,000` calls deep. Python stops at about `1,000` nested calls by default, so the program crashes with a `RecursionError`.

## Solution 2: Iterative Preorder with a Stack

We do the exact same preorder, but with our own stack instead of recursion. A plain list works as a stack: `append` pushes on top and `pop` takes from the top.

- Pop a node and add its value to its diagonal's bucket.
- Push its right child first, then its left child. The left child ends up on top, so it is visited first. That is preorder: node, left subtree, right subtree.

The stack only stores node indexes. So we keep each node's diagonal in a list `diagonal`, and fill it in when we push a child: the right child gets the same diagonal, the left child gets one more.

### Python Code

```python
from typing import List


class BinaryTreeDiagonalTraversal:
    def __init__(self):
        # values[i], left[i] and right[i] describe node i
        self.values = []
        self.left = []
        self.right = []

    def diagonalTraversal(self, tree: List[str]) -> List[int]:
        self.readTree(tree)

        # buckets[d] holds the values of diagonal d, in preorder order
        buckets = []

        # diagonal[i] is the diagonal number of node i
        diagonal = [0] * len(self.values)

        # our own stack instead of recursion, so deep trees are not a problem
        stack = [0]

        while stack:
            node = stack.pop()
            d = diagonal[node]

            # the first node of a new diagonal opens a new bucket
            if d == len(buckets):
                buckets.append([])
            buckets[d].append(self.values[node])

            # push right first, so the left child is popped first (preorder)
            if self.right[node] != -1:
                diagonal[self.right[node]] = d
                stack.append(self.right[node])
            if self.left[node] != -1:
                diagonal[self.left[node]] = d + 1
                stack.append(self.left[node])

        # diagonal 0 first, then diagonal 1, and so on
        result = []
        for bucket in buckets:
            result.extend(bucket)
        return result

    def readTree(self, tree: List[str]) -> None:
        # turns every "value,leftIndex,rightIndex" string into the three lists
        n = len(tree)
        self.values = [0] * n
        self.left = [0] * n
        self.right = [0] * n
        for i in range(n):
            parts = tree[i].split(",")
            self.values[i] = int(parts[0])
            self.left[i] = int(parts[1])
            self.right[i] = int(parts[2])
```

### Complexity

- **Time:** `O(n)`, every node is pushed and popped once.
- **Space:** `O(n)` for the lists, the stack and the buckets.

## Solution 3: Right Chains with a Queue

Look at diagonal `0` again: `7, 15, 20, 25`. It is the root, then its right child, then that node's right child, and so on. Every diagonal is made of such **right chains**, and every chain except the root's starts at a left child.

So we can skip the buckets and build the answer directly:

- Keep a queue of chain starts. Begin with the root.
- Take a start out of the queue and walk down its right chain, adding each value to the answer.
- When a node on the chain has a left child, that child starts a chain on the next diagonal. Add it to the queue.

A queue is first in, first out. All chains of one diagonal enter the queue before any chain of the next diagonal, so the diagonals come out in order.

We use `collections.deque` as the queue, because `popleft()` takes from the front in `O(1)`. A plain list would need `pop(0)`, which costs `O(n)` every time.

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

### Python Code

```python
from collections import deque
from typing import List


class BinaryTreeDiagonalTraversal:
    def __init__(self):
        # values[i], left[i] and right[i] describe node i
        self.values = []
        self.left = []
        self.right = []

    def diagonalTraversal(self, tree: List[str]) -> List[int]:
        self.readTree(tree)
        result = []

        # first node of every right chain we still have to walk
        queue = deque([0])

        while queue:
            node = queue.popleft()

            # walk down the right chain, all of its nodes share one diagonal
            while node != -1:
                result.append(self.values[node])

                # a left child starts a new chain on the next diagonal
                if self.left[node] != -1:
                    queue.append(self.left[node])
                node = self.right[node]

        return result

    def readTree(self, tree: List[str]) -> None:
        # turns every "value,leftIndex,rightIndex" string into the three lists
        n = len(tree)
        self.values = [0] * n
        self.left = [0] * n
        self.right = [0] * n
        for i in range(n):
            parts = tree[i].split(",")
            self.values[i] = int(parts[0])
            self.left[i] = int(parts[1])
            self.right[i] = int(parts[2])
```

### Complexity

- **Time:** `O(n)`, every node is added to the answer once.
- **Space:** `O(n)` for the lists and the queue.