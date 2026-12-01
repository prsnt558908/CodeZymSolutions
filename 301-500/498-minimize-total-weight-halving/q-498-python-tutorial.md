# Minimize Total Weight After Halving Operations in Python

#### Problem Statement
[https://codezym.com/question/498-minimize-total-weight-halving](https://codezym.com/question/498-minimize-total-weight-halving)

The core idea: every operation should remove as much weight as it can, and halving the heaviest item always removes the most. So the whole solution is one **greedy** rule: **always halve the heaviest item**.

We will first follow this rule with a simple loop that scans the whole list every time. Then we will make it fast with a **max heap**, which always keeps the heaviest item ready on top.


## Why Halve the Heaviest Item?

Halving `w` turns it into `floor(w / 2)`, so it removes `w - floor(w / 2)` from the total. That is about half of `w`, so a heavier item never gives a smaller drop. For example, halving `16` removes `8`, but halving `3` removes only `2`.


Could it be smarter to skip the heaviest item now and halve it later? No. Halving an item only makes it lighter, so its next halving never removes more. No move later can remove more than the best move right now, so taking it first never hurts.


A weight of `0` stays `0` when halved. So once every item is `0`, the remaining operations just remove nothing, as in Example 2. No special case is needed.


## Solution 1: Scan the List Every Time

The most direct way to follow the rule: for every operation, check all items, find the heaviest one and halve it.

```python
items = list(weights)
for _ in range(operations):
    # check every item to find the heaviest one
    max_index = 0
    for i in range(1, len(items)):
        if items[i] > items[max_index]:
            max_index = i
    items[max_index] //= 2

return sum(items)
```

**The problem:** each operation checks all `n` items, so this takes `O(n * operations)` time. With `100,000` items and `100,000` operations, that is about 10 billion steps, which is far too slow.


All that work is done just to find one item: the heaviest. If a data structure kept the heaviest item ready for us, we would not need the scan at all.


## Solution 2: Max Heap

A **max heap** always keeps the largest value on top. Taking out the top value and adding a new value both take only `O(log n)` time. That is exactly what one operation needs:

1. Take the heaviest weight `w` out of the heap.
2. Subtract the drop, `w - w // 2`, from a running `total`.
3. Put `w // 2` back into the heap.


Why put it back? A halved item can still be the heaviest one later. In Example 1, `16` becomes `8`, and the third operation halves that same `8` again.


Python's `heapq` functions `heappush` and `heappop` work as a min heap, where the smallest value is on top. The usual trick is to store every weight as a negative number. Then the heaviest item has the smallest value and sits on top. For example, `16` is stored as `-16`, which is smaller than `-9`.


**Careful:** always halve the positive weight, not the stored negative one. Python's `//` rounds down toward minus infinity, so `-7 // 2` is `-4`. That would turn `7` into `4` instead of `3`.


### Dry Run (Example 1)

`weights = [4, 9, 16, 3]` and `operations = 3`, so the starting total is `32`.

| Operation | Heaviest | Becomes | Removed | Total |
|---|---|---|---|---|
| 1 | 16 | 8 | 8 | 24 |
| 2 | 9 | 4 | 5 | 19 |
| 3 | 8 | 4 | 4 | 15 |

The answer is `15`.


### Python Code

```python
import heapq
from typing import List


class MinimizeTotalWeight:
    def __init__(self):
        pass

    def minimizeTotalWeight(self, weights: List[int], operations: int) -> int:
        """
        Greedy: every operation halves the heaviest item,
        because that removes the most weight.
        A max heap gives us the heaviest item quickly.
        """
        # Negative weights turn heapq's min heap into a max heap
        max_heap = [-weight for weight in weights]
        heapq.heapify(max_heap)
        total = sum(weights)

        for _ in range(operations):
            heaviest = -heapq.heappop(max_heap)
            halved = heaviest // 2  # halve the positive value

            # This halving removes (heaviest - halved) from the total
            total -= heaviest - halved

            # Put it back. It may still be the heaviest later.
            heapq.heappush(max_heap, -halved)

        return total
```


### Complexity

- **Time:** `O(n + operations * log n)`. `heapify` builds the heap in `O(n)`, and each operation costs `O(log n)`.
- **Space:** `O(n)` for the heap.