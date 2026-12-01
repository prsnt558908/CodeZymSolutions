# Minimum Swaps to Group Packages on a Circular Conveyor Belt in Java

#### Problem Statement
[https://codezym.com/question/499-min-swaps-group-packages](https://codezym.com/question/499-min-swaps-group-packages)

Say the belt has `k` packages. At the end, these `k` packages must fill some `k` consecutive slots. We call a run of `k` consecutive slots a **window**. So the real question is: **which window should become the final group?**

For any window, the number of swaps needed is just the number of empty slots inside it. So we look for the window that already holds the **most packages**, and the answer is `k` minus that number.

We will first count every window one by one. Then we will speed it up with a **sliding window**, which updates the count as the window moves, instead of counting again from scratch.

## Why Swaps = Empty Slots in the Window

Pick any window, and say it has `e` empty slots.

The window has `k` slots and the belt has `k` packages. So exactly `e` packages are sitting outside the window.

Swap each empty slot inside with one package outside. After `e` swaps, the window is full.

We can't do it in fewer swaps. One swap can bring at most one new package into the window, and the window is missing `e` packages.

In Example 1, `k = 3`. The window of slots `0, 1, 2` holds `[1, 0, 1]`. Its only empty slot is slot `1`, and the only package outside is in slot `5`. One swap is enough.

## Handling the Circular Belt

The group may wrap around from slot `n - 1` to slot `0`. So a window can start at any of the `n` slots, which gives us `n` windows to check.

The window that starts at `start` covers slots `start` to `start + k - 1`. Some of these can go past `n - 1`, and `% n` brings them back to the front.

For example, with `n = 7` and `k = 3`, the window starting at slot `5` covers slots `5, 6, 0`.

## Basic Solution: Count Every Window

For every start, count the packages in its `k` slots.

```java
// n = belt size, k = total packages
int maxPackages = 0;

// try every slot as the start of the window
for (int start = 0; start < n; start++) {
    int packages = 0;
    for (int j = 0; j < k; j++) {
        packages += belt.get((start + j) % n);
    }
    maxPackages = Math.max(maxPackages, packages);
}

return k - maxPackages;
```

This gives the right answer, but it is slow. We check `n` windows and count `k` slots in each, so it takes `O(n * k)` time. With `n = 100,000` and `k = 50,000`, that is about 5 billion steps.

The waste is easy to spot. Two windows next to each other share `k - 1` slots, but we count those slots again from scratch.

## Optimal Solution: Sliding Window

Say the window moves forward by one slot, so it now starts at `start`. Only two slots change:

- slot `start - 1` leaves the window
- slot `(start + k - 1) % n` enters the window

So we subtract the leaving slot's value and add the entering slot's value. Each move now takes just two steps.

Here is Example 1 again, with `belt = [1, 0, 1, 0, 0, 1, 0]` and `k = 3`:

| start | slots in window | slot leaving | slot entering | packages in window |
|---|---|---|---|---|
| 0 | 0, 1, 2 | - | - | 2 |
| 1 | 1, 2, 3 | 0 (package) | 3 (empty) | 1 |
| 2 | 2, 3, 4 | 1 (empty) | 4 (empty) | 1 |
| 3 | 3, 4, 5 | 2 (package) | 5 (package) | 1 |
| 4 | 4, 5, 6 | 3 (empty) | 6 (empty) | 1 |
| 5 | 5, 6, 0 | 4 (empty) | 0 (package) | 2 |
| 6 | 6, 0, 1 | 5 (package) | 1 (empty) | 1 |

The best window holds `2` packages, so the answer is `3 - 2 = 1`.

Two edge cases:

- **No packages** (`k = 0`): we return `0` right away.
- **Full belt** (`k = n`): no extra code is needed. Every window is the whole belt, so it holds all `k` packages and the answer comes out as `0`.

**Time complexity:** `O(n)`. We count the first window once, then make `n - 1` moves of two steps each.

**Space complexity:** `O(1)`. We only keep two counters, `packagesInWindow` and `maxPackages`.

## Java Code

```java
import java.util.*;

public class MinimumSwapsToGroupPackages {
    public MinimumSwapsToGroupPackages() {
    }

    public int minSwapsToGroupPackages(List<Integer> belt) {
        int n = belt.size();

        // k = total packages = length of the final group
        int k = 0;
        for (int slot : belt) {
            k += slot;
        }

        // no packages, nothing to group
        if (k == 0) {
            return 0;
        }

        // count packages in the first window: slots 0 to k - 1
        int packagesInWindow = 0;
        for (int i = 0; i < k; i++) {
            packagesInWindow += belt.get(i);
        }
        int maxPackages = packagesInWindow;

        // move the window start one slot at a time, from 1 to n - 1
        for (int start = 1; start < n; start++) {
            // slot (start - 1) leaves the window
            packagesInWindow -= belt.get(start - 1);

            // slot (start + k - 1) enters the window, % n wraps it around the belt
            packagesInWindow += belt.get((start + k - 1) % n);

            maxPackages = Math.max(maxPackages, packagesInWindow);
        }

        // each empty slot in the best window needs exactly one swap
        return k - maxPackages;
    }
}
```