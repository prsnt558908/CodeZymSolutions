# Longest Lit Stretch After One Street Lamp Repair in Python

#### Problem Statement
[https://codezym.com/question/503-longest-lit-stretch-repair](https://codezym.com/question/503-longest-lit-stretch-repair)

The core idea: after the repair, the whole block is lit, so it **joins the lit lamps right next to it** on both sides. In Example 1, repairing lamps 2 and 3 joins the 2 lit lamps on their left and the 3 lit lamps on their right, giving `2 + 2 + 3 = 7`.


So for every block position:

```
stretch = lit lamps just before the block + blockSize + lit lamps just after the block
```

We will first try every block and find these lit lamps by walking left and right. Then we will make it fast by **counting the lit lamps once, in two lists**, so each block is checked in `O(1)` time.


## Why Only Look Around the Block?

After the repair, there can still be an old lit stretch that does not touch the block. Can it be the answer? It can never beat the best block. If we place the block on that old stretch instead, we get a stretch at least as long:

- If the old stretch has at least `blockSize` lamps, put the block inside it. Nothing changes, and now the stretch contains the block.
- If it has fewer lamps, cover it fully with the block. The new stretch has at least `blockSize` lamps, which is more.


So we only need to measure the stretch around the block, for every block position.


## Solution 1: Walk Left and Right From Every Block

For every block from `start` to `end`, all its lamps are lit. So we walk left from `start` and right from `end` while the next lamp is lit.

```python
n = len(lamps)
best = 0
for start in range(n - blockSize + 1):
    end = start + blockSize - 1

    # walk left while the next lamp is lit
    left = start
    while left > 0 and lamps[left - 1] == 'L':
        left -= 1

    # walk right while the next lamp is lit
    right = end
    while right < n - 1 and lamps[right + 1] == 'L':
        right += 1

    # lamps left to right now form one lit stretch
    best = max(best, right - left + 1)
return best
```

**The problem:** we count the same lit lamps again and again. If all lamps are lit and `blockSize` is `1`, every block walks over the whole street. That is `O(n²)` time, about 10 billion steps for `100,000` lamps, which is far too slow.


Each walk only answers two questions: how many lit lamps are just before the block, and how many are just after it. We can prepare these answers once for every lamp.


## Solution 2: Count the Lit Lamps Once

Before trying any block, we fill two lists:

- `lit_ending_at[i]`: how many lit lamps in a row end at lamp `i`.
- `lit_starting_at[i]`: how many lit lamps in a row start at lamp `i`.

For a dark lamp, both values are `0`.


`lit_ending_at` is filled from left to right. A lit lamp gets the value of the lamp before it, plus `1`. A dark lamp stays at `0`. `lit_starting_at` is filled the same way, but from right to left.


Now, for a block from `start` to `end`, the lit lamps just before it are `lit_ending_at[start - 1]`, and the lit lamps just after it are `lit_starting_at[end + 1]`. So:

```
stretch = lit_ending_at[start - 1] + blockSize + lit_starting_at[end + 1]
```

If the block starts at the first lamp or ends at the last lamp, there is nothing on that side, so we use `0`.


**Careful:** in Python, index `-1` means the last item of a list. So with `start = 0`, `lit_ending_at[start - 1]` gives no error. It quietly reads the last lamp instead. That is why the code checks `start > 0` first.


A list is the right fit here because every lamp needs exactly one number, and reading it by index takes `O(1)`. The long walk from Solution 1 becomes a single lookup.


### Dry Run (Example 1)

`lamps = "LLDDLLLDL"` and `blockSize = 2`.

| Lamp | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|---|
| State | L | L | D | D | L | L | L | D | L |
| `lit_ending_at` | 1 | 2 | 0 | 0 | 1 | 2 | 3 | 0 | 1 |
| `lit_starting_at` | 2 | 1 | 0 | 0 | 3 | 2 | 1 | 0 | 1 |

A few of the blocks:

| Block | Lit lamps before | Block | Lit lamps after | Stretch |
|---|---|---|---|---|
| lamps 0 to 1 | street start, so `0` | 2 | `lit_starting_at[2] = 0` | 2 |
| lamps 2 to 3 | `lit_ending_at[1] = 2` | 2 | `lit_starting_at[4] = 3` | **7** |
| lamps 7 to 8 | `lit_ending_at[6] = 3` | 2 | street end, so `0` | 5 |

The best block is lamps 2 to 3, so the answer is `7`.


### Python Code

```python
class LongestLitStretch:
    def __init__(self):
        pass

    def longestLitStretch(self, lamps: str, blockSize: int) -> int:
        """
        The repaired block joins the lit lamps right next to it on both sides.
        We try every block position and read those lit lamps from two
        lists that are filled once in advance.
        """
        n = len(lamps)

        # lit_ending_at[i] = number of lit lamps in a row that end at lamp i
        lit_ending_at = [0] * n
        for i in range(n):
            if lamps[i] == 'L':
                lit_ending_at[i] = (lit_ending_at[i - 1] if i > 0 else 0) + 1

        # lit_starting_at[i] = number of lit lamps in a row that start at lamp i
        lit_starting_at = [0] * n
        for i in range(n - 1, -1, -1):
            if lamps[i] == 'L':
                lit_starting_at[i] = (lit_starting_at[i + 1] if i < n - 1 else 0) + 1

        best = 0
        # Try every block from start to end. It must fit inside the street.
        for start in range(n - blockSize + 1):
            end = start + blockSize - 1

            # Lit lamps right before and right after the block (0 at the street ends)
            before = lit_ending_at[start - 1] if start > 0 else 0
            after = lit_starting_at[end + 1] if end < n - 1 else 0

            best = max(best, before + blockSize + after)

        return best
```


### Complexity

- **Time:** `O(n)`. One pass fills each list, and one more pass tries every block.
- **Space:** `O(n)` for the two lists.