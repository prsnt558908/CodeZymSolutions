# Circular Buffer With Three Task Priority Levels in Python

#### Problem Statement
[https://codezym.com/question/493-priority-circular-buffer](https://codezym.com/question/493-priority-circular-buffer)


Think of the buffer as `capacity` slots. Each slot is either **free** or holds **one task**.

The whole solution is **four linked lists that run through these slots**: a **free list** of empty slots, and **one queue per priority** that keeps its tasks from oldest to newest. All four lists share a single `next` array, so all tasks stay in one fixed-size buffer.

Push takes a free slot and adds it to the end of its priority queue. Pop takes the first slot of the highest priority queue that is not empty, and gives that slot back to the free list. Both run in `O(1)`.


## What Makes This Tricky

A normal circular buffer has one `head` and one `tail`. New tasks go in at the tail and old tasks leave from the head, so tasks must leave in the same order they came in.

Here that is not true. A newer priority `1` task can leave before an older priority `3` task. This leaves an empty hole in the middle of the buffer, and a normal circular buffer cannot reuse it.

The problem also wants one shared buffer. So we cannot give each priority its own separate queue or its own fixed part of the buffer. In Example 2, the slot freed by task `7` (priority `2`) is later used by task `9` (priority `3`).


## Brute Force: Scan the Whole Buffer

The simplest idea: for every slot, store whether it is used, its task id, its priority and its push time. The push time comes from a counter that goes up by one on every push, so a smaller push time means the task came earlier.

Push scans for any empty slot:

```python
def __init__(self, capacity: int):
    self.capacity = capacity
    self.used = [False] * capacity  # used[slot] is True when the slot holds a task
    self.taskIds = [0] * capacity
    self.priorities = [0] * capacity
    self.pushTime = [0] * capacity  # smaller push time means pushed earlier
    self.clock = 0                  # goes up by one on every push

def push(self, taskId: int, priority: int) -> bool:
    # look for any empty slot
    for slot in range(self.capacity):
        if not self.used[slot]:
            self.used[slot] = True
            self.taskIds[slot] = taskId
            self.priorities[slot] = priority
            self.pushTime[slot] = self.clock
            self.clock += 1
            return True
    return False  # buffer is full
```

Pop scans every slot and picks the task with the smallest priority number. On a tie, the smaller push time wins. Python compares tuples item by item, so the key `(priority, pushTime)` does both checks at once:

```python
def pop(self) -> int:
    # smallest priority number wins, then the earliest push time
    best, bestKey = -1, None
    for slot in range(self.capacity):
        if not self.used[slot]:
            continue
        key = (self.priorities[slot], self.pushTime[slot])
        if best == -1 or key < bestKey:
            best, bestKey = slot, key
    if best == -1:
        return -1  # buffer is empty
    self.used[best] = False
    return self.taskIds[best]
```

### Problems With This Approach

Both methods scan up to `capacity` slots, so every call costs `O(capacity)`. With `200,000` calls and `capacity = 100,000`, that is up to `2 * 10^10` steps. That is far too slow.

There are two slow parts:

1. Finding a free slot.
2. Finding the oldest task of the highest priority.

We fix both with linked lists that live inside the buffer itself.


## Optimal Solution: Linked Lists Inside the Buffer

### Fix 1: A Free List for Empty Slots

Link all free slots into one chain, like a linked list. `freeHead` is the first slot in this chain.

- **Push** takes the slot at `freeHead` and moves `freeHead` to the next free slot.
- **Pop** puts the slot it just emptied at the front of the chain.

Both are `O(1)`. Any free slot works for a new task, so using the front of the chain is the simplest choice.

If `freeHead` is `-1`, no free slot is left. The buffer is full and push returns `False`.

### Fix 2: One Queue Per Priority

For each priority, link its task slots in push order. `head[p]` is the slot of the oldest task with priority `p`, and `tail[p]` is the slot of the newest one.

- **Push** links the new slot after `tail[priority]`, so tasks of the same priority stay in push order.
- **Pop** checks `head[1]`, then `head[2]`, then `head[3]`, and removes the first one that exists. That is at most 3 checks.

The push time from the brute force is not needed anymore. The order inside each queue already tells us which task came first.

### One `next` Array for All Four Lists

Where do we store all these links? A slot is always in exactly one list: the free list or one of the three priority queues. So every slot needs just **one** link.

`next[slot]` is the slot that comes after `slot` in its list. `-1` means `slot` is the last one. When a slot moves to another list, we simply overwrite its `next` value.

So two arrays of size `capacity`, `taskIds` and `next` (plain Python lists), plus `freeHead` and the three heads and tails, are all we need. Everything is created once in `__init__` and never grows, just like a real fixed-size buffer.

### Walkthrough of Example 2

Each list is shown as slot numbers with the task id in brackets. For example, `0(7)` means slot `0` holds task `7`.

| Call | Returns | Free list | Priority queues |
|---|---|---|---|
| start | | `0 -> 1` | all empty |
| `push(7, 2)` | `True` | `1` | P2: `0(7)` |
| `push(8, 2)` | `True` | empty | P2: `0(7) -> 1(8)` |
| `pop()` | `7` | `0` | P2: `1(8)` |
| `push(9, 3)` | `True` | empty | P2: `1(8)`, P3: `0(9)` |
| `push(10, 1)` | `False` | empty | P2: `1(8)`, P3: `0(9)` |
| `pop()` | `8` | `1` | P3: `0(9)` |
| `push(10, 1)` | `True` | empty | P1: `1(10)`, P3: `0(9)` |
| `pop()` | `10` | `1` | P3: `0(9)` |
| `pop()` | `9` | `0 -> 1` | all empty |
| `pop()` | `-1` | `0 -> 1` | all empty |

Look at slot `0`. It first holds task `7` with priority `2`. Once task `7` leaves, the same slot holds task `9` with priority `3`. This is how all priorities share the free slots.

### Python Code

```python
class PriorityCircularBuffer:
    """
    One shared buffer stores the tasks of all three priorities.

    Every slot of the buffer is always in exactly one of four lists:
    the free list, or the queue of priority 1, 2 or 3.
    So one next array is enough to link all four lists.
    """

    def __init__(self, capacity: int):
        # taskIds[slot] is the task stored in that slot
        self.taskIds = [0] * capacity

        # next[slot] is the slot that comes after it in its list, -1 means end of list
        # at the start every slot is free: 0 -> 1 -> 2 -> ... -> capacity - 1
        self.next = list(range(1, capacity)) + [-1]

        # first slot of the free list, -1 means the buffer is full
        self.freeHead = 0

        # head[p] is the oldest task slot of priority p, tail[p] is the newest
        # -1 means the queue is empty. Index 0 is not used.
        self.head = [-1, -1, -1, -1]
        self.tail = [-1, -1, -1, -1]

    def push(self, taskId: int, priority: int) -> bool:
        if self.freeHead == -1:
            return False  # no free slot left

        # take the first free slot
        slot = self.freeHead
        self.freeHead = self.next[slot]

        # store the task, it becomes the newest task of its priority
        self.taskIds[slot] = taskId
        self.next[slot] = -1

        # add the slot at the end of its priority queue
        if self.tail[priority] == -1:
            self.head[priority] = slot
        else:
            self.next[self.tail[priority]] = slot
        self.tail[priority] = slot
        return True

    def pop(self) -> int:
        # check priority 1 first, then 2, then 3
        for priority in range(1, 4):
            slot = self.head[priority]
            if slot == -1:
                continue  # no task of this priority

            # remove the oldest task of this priority
            self.head[priority] = self.next[slot]
            if self.head[priority] == -1:
                self.tail[priority] = -1  # the queue became empty

            # give the slot back to the free list so any priority can reuse it
            self.next[slot] = self.freeHead
            self.freeHead = slot
            return self.taskIds[slot]
        return -1  # buffer is empty
```


## Complexity

- **Time:** `push()` and `pop()` are both `O(1)`. Pop looks at no more than 3 queue heads. The constructor takes `O(capacity)` to link all slots into the free list once.
- **Space:** `O(capacity)` for the `taskIds` and `next` arrays.