# Minimize Total Weight After Halving Operations in Java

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

```java
List<Integer> items = new ArrayList<>(weights);
for (int op = 0; op < operations; op++) {
    // check every item to find the heaviest one
    int maxIndex = 0;
    for (int i = 1; i < items.size(); i++) {
        if (items.get(i) > items.get(maxIndex)) {
            maxIndex = i;
        }
    }
    items.set(maxIndex, items.get(maxIndex) / 2);
}

long total = 0;
for (int weight : items) {
    total += weight;
}
return total;
```

**The problem:** each operation checks all `n` items, so this takes `O(n * operations)` time. With `100,000` items and `100,000` operations, that is about 10 billion steps, which is far too slow.


All that work is done just to find one item: the heaviest. If a data structure kept the heaviest item ready for us, we would not need the scan at all.


## Solution 2: Max Heap

A **max heap** always keeps the largest value on top. Taking out the top value and adding a new value both take only `O(log n)` time. That is exactly what one operation needs:

1. Take the heaviest weight `w` out of the heap.
2. Subtract the drop, `w - w / 2`, from a running `total`.
3. Put `w / 2` back into the heap.


Why put it back? A halved item can still be the heaviest one later. In Example 1, `16` becomes `8`, and the third operation halves that same `8` again.


Java's `PriorityQueue` is a min heap by default. Passing `Collections.reverseOrder()` turns it into a max heap. Also, weights are never negative, so integer division `w / 2` already rounds down, which is exactly `floor(w / 2)`.


### Dry Run (Example 1)

`weights = [4, 9, 16, 3]` and `operations = 3`, so the starting total is `32`.

| Operation | Heaviest | Becomes | Removed | Total |
|---|---|---|---|---|
| 1 | 16 | 8 | 8 | 24 |
| 2 | 9 | 4 | 5 | 19 |
| 3 | 8 | 4 | 4 | 15 |

The answer is `15`.


### Java Code

```java
import java.util.Collections;
import java.util.List;
import java.util.PriorityQueue;

public class MinimizeTotalWeight {
    public MinimizeTotalWeight() {
    }

    /**
     * Greedy: every operation halves the heaviest item,
     * because that removes the most weight.
     * A max heap gives us the heaviest item quickly.
     */
    public long minimizeTotalWeight(List<Integer> weights, int operations) {
        // Max heap: the heaviest item is always on top
        PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Collections.reverseOrder());

        // long, because 100,000 weights of up to 10^9 can add up to 10^14
        long total = 0;
        for (int weight : weights) {
            maxHeap.add(weight);
            total += weight;
        }

        for (int i = 0; i < operations; i++) {
            int heaviest = maxHeap.poll();
            int halved = heaviest / 2;

            // This halving removes (heaviest - halved) from the total
            total -= heaviest - halved;

            // Put it back. It may still be the heaviest later.
            maxHeap.add(halved);
        }
        return total;
    }
}
```


### Complexity

- **Time:** `O((n + operations) * log n)`. Adding all `n` weights to the heap costs `O(n log n)`, and each operation costs `O(log n)`.
- **Space:** `O(n)` for the heap.