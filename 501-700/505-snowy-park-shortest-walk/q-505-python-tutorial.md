# Shortest Walk Through a Snowy Park With Shoveling in Python

#### Problem Statement
[https://codezym.com/question/505-snowy-park-shortest-walk](https://codezym.com/question/505-snowy-park-shortest-walk)


Every step costs the same, so **Breadth First Search (BFS)** finds the fewest steps on a grid. Part 1 is plain BFS over the clear squares. Part 2 is the same BFS, but each position also remembers how many shovels were used to get there.

Part 3 needs no BFS at all. A walk as short as the no-snow walk can only move **down and right**, so a small table filled row by row (dynamic programming) gives the answer.

We will solve the parts in order. Each part builds on the one before it.


## Part 1: Shortest Walk Without Shoveling

BFS starts at the gate and explores the park in rings. First it finds every square 1 step away, then every square 2 steps away, and so on.

It needs two things:

- **A queue (`deque`).** Squares come out in the same order they went in, so every 1-step square comes out before any 2-step square. That is why the first time the stand comes out of the queue, we have the shortest walk.
- **A `visited` grid.** Each square enters the queue only once. A later arrival can never be faster than the first one.

```python
def shortestWalk(self, park: List[str]) -> int:
    rows, cols = len(park), len(park[0])
    visited = [[False] * cols for _ in range(rows)]
    queue = deque([(0, 0, 0)])  # each item: (row, col, steps)
    visited[0][0] = True

    while queue:
        r, c, steps = queue.popleft()
        if r == rows - 1 and c == cols - 1:
            return steps
        for nr, nc in ((r + 1, c), (r - 1, c), (r, c + 1), (r, c - 1)):
            if nr < 0 or nr >= rows or nc < 0 or nc >= cols:
                continue  # outside the park
            if park[nr][nc] == '*' or visited[nr][nc]:
                continue  # snowy, or already reached
            visited[nr][nc] = True
            queue.append((nr, nc, steps + 1))

    return -1  # the stand cannot be reached
```

Here are the step counts BFS finds for Example 1. The stand gets `16`.

```
 0   1   2   3   4   5
 1   *   *   *   5   *
 *   *   8   7   6   7
 *  10   9   8   *   *
 *  11   *   *   *   *
13  12  13  14  15  16
```

Each square enters the queue at most once, so this takes O(rows × cols) time.


## Part 2: Shortest Walk With at Most `shovelLimit` Shovels

### First Try: Part 1 With a Shovel Counter

The natural first idea is to reuse Part 1 as it is, with the same `visited` grid. We let the keeper step on snow, store the shovels used so far in each queue item, and refuse any move that needs more than `shovelLimit` shovels.

This gives wrong answers. Look at this park with `shovelLimit = 1`:

```
. * . * . .
. . . * * .
```

The only way to the stand is to arrive at `(0,2)` with the shovel still unused, and then shovel `(0,3)`.

- BFS first reaches `(0,2)` after 2 steps, by shoveling `(0,1)`. It marks `(0,2)` as visited.
- The keeper can also reach `(0,2)` after 4 steps along the bottom row, still holding the shovel. But `(0,2)` is already visited, so BFS throws this arrival away.

So BFS returns `-1`. The right answer is `8`: (0,0) → (1,0) → (1,2) → (0,2) → (0,5) → (1,5), shoveling `(0,3)` on the way.


### The Fix: Add the Shovel Count to the State

Standing on a square with a shovel in hand is a different situation from standing there with none. So we treat them as different states:

> **state = (row, col, shovels used)**

The `visited` grid gets a third index: `visited[r][c][used]`. A new arrival at a square is now kept if it used a different number of shovels than the earlier arrivals.

The rest of BFS stays the same. Stepping on a snowy square adds 1 to `used`, and a move is allowed only while `used <= shovelLimit`. States still leave the queue in order of steps, so the first time the stand comes out, we have the answer.

In the park above, `(0,2)` is now reached twice: with `used = 1` after 2 steps, and with `used = 0` after 4 steps. The second state shovels `(0,3)` and reaches the stand in 8 steps.

Part 1 is just Part 2 with `shovelLimit = 0`. So in the final code, `shortestWalk` simply calls `self.shortestWalkWithShoveling(park, 0)`.


### Shortcut for a Big Shovel Limit

The `visited` grid has `rows × cols × (shovelLimit + 1)` entries, and `shovelLimit` can be as big as 1600. That is over 2.5 million states. We can skip almost all of them.

The stand is `rows - 1` rows down and `cols - 1` columns right of the gate. So no walk can be shorter than `rows + cols - 2` steps. A walk of that length that only goes down and right has `rows + cols - 3` squares between the gate and the stand.

So if `shovelLimit >= rows + cols - 3`, the keeper can take any such walk and shovel every snowy square on it. We return `rows + cols - 2` right away.

Otherwise `shovelLimit` is at most 76, and BFS has at most `40 × 40 × 77 = 123,200` states.


## Part 3: Fewest Squares to Shovel

With no snow, the shortest walk takes `rows + cols - 2` steps. We need the fewest shovels that still allow a walk of that length.


### Simple Solution: Reuse Part 2

Try `k = 0, 1, 2, ...` and stop at the first `k` for which Part 2 returns `rows + cols - 2`.

```python
def fewestSquaresToShovel(self, park: List[str]) -> int:
    no_snow_steps = len(park) + len(park[0]) - 2
    k = 0
    while self.shortestWalkWithShoveling(park, k) != no_snow_steps:
        k += 1
    return k
```

The loop always stops, because the shortcut returns `rows + cols - 2` once `k` reaches `rows + cols - 3`.

This works, but it can run BFS up to 77 times. Looking at the shape of a shortest walk gives a much faster solution.


### Better Solution: Walks That Only Go Down and Right

A walk of `rows + cols - 2` steps has exactly enough steps for the `rows - 1` down moves and `cols - 1` right moves it needs. There is no room for even one up or left step, because each one would need an extra step to undo it.

That turns Part 3 into a simpler question:

> Among all walks that only go down and right, which one crosses the fewest snowy squares?

Such a walk enters square `(r, c)` either from above, `(r - 1, c)`, or from the left, `(r, c - 1)`. Let `min_snow[r][c]` be the fewest snowy squares on a down/right walk from the gate to `(r, c)`. Then:

```
min_snow[r][c] = (1 if (r, c) is snowy, else 0) + min(min_snow[r - 1][c], min_snow[r][c - 1])
```

Squares in the first row can only be entered from the left, and squares in the first column only from above. We fill the table row by row, and the answer is `min_snow[rows - 1][cols - 1]`.

Here is the table for Example 6. The bottom-right value is `3`, which is the answer.

```
park          min_snow
. * . . .     0 1 1 1 1
* * . . *     1 2 1 1 2
* . . . *     2 2 1 1 2
* . * * *     3 2 2 2 3
* . . * .     4 2 2 3 3
```

Each square is filled once, so this takes O(rows × cols) time.


## Complexity

- **Part 1:** O(rows × cols) time and space.
- **Part 2:** O(rows × cols × (shovelLimit + 1)) time and space. BFS only runs when `shovelLimit < rows + cols - 3`, so this is at most about 123,000 states.
- **Part 3:** O(rows × cols) time and space.


## Final Code

```python
from collections import deque
from typing import List


class SnowyPark:
    def __init__(self):
        pass

    def shortestWalk(self, park: List[str]) -> int:
        """Part 1: no shoveling allowed.
        This is the same as Part 2 with a shovel limit of 0."""
        return self.shortestWalkWithShoveling(park, 0)

    def shortestWalkWithShoveling(self, park: List[str], shovelLimit: int) -> int:
        """Part 2: BFS where each state is (row, col, shovels used so far).
        Returns the fewest steps to the stand, or -1 if it cannot be reached."""
        rows, cols = len(park), len(park[0])

        # A down/right walk has at most rows + cols - 3 snowy squares.
        # With that many shovels, the no-snow shortest walk is always possible.
        if shovelLimit >= rows + cols - 3:
            return rows + cols - 2

        # visited[r][c][used] is True once we reach (r, c) after shoveling 'used' squares
        visited = [[[False] * (shovelLimit + 1) for _ in range(cols)] for _ in range(rows)]
        queue = deque([(0, 0, 0, 0)])  # each item: (row, col, used, steps)
        visited[0][0][0] = True

        while queue:
            r, c, used, steps = queue.popleft()

            # states leave the queue in order of steps, so the first arrival is the shortest
            if r == rows - 1 and c == cols - 1:
                return steps

            for nr, nc in ((r + 1, c), (r - 1, c), (r, c + 1), (r, c - 1)):
                if nr < 0 or nr >= rows or nc < 0 or nc >= cols:
                    continue  # outside the park
                # stepping on a snowy square costs one shovel
                next_used = used + 1 if park[nr][nc] == '*' else used
                if next_used > shovelLimit or visited[nr][nc][next_used]:
                    continue
                visited[nr][nc][next_used] = True
                queue.append((nr, nc, next_used, steps + 1))

        return -1  # the stand cannot be reached

    def fewestSquaresToShovel(self, park: List[str]) -> int:
        """Part 3: a walk as short as the no-snow walk only goes down and right.
        min_snow[r][c] = fewest snowy squares on a down/right walk from the gate to (r, c)."""
        rows, cols = len(park), len(park[0])
        min_snow = [[0] * cols for _ in range(rows)]

        for r in range(rows):
            for c in range(cols):
                here = 1 if park[r][c] == '*' else 0
                if r == 0 and c == 0:
                    min_snow[r][c] = here  # the gate
                elif r == 0:
                    min_snow[r][c] = min_snow[r][c - 1] + here  # can only come from the left
                elif c == 0:
                    min_snow[r][c] = min_snow[r - 1][c] + here  # can only come from above
                else:
                    min_snow[r][c] = min(min_snow[r - 1][c], min_snow[r][c - 1]) + here

        return min_snow[rows - 1][cols - 1]
```