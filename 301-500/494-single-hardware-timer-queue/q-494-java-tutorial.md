# Software Timer Queue on a Single Hardware Timer in Java

#### Problem Statement
[https://codezym.com/question/494-single-hardware-timer-queue](https://codezym.com/question/494-single-hardware-timer-queue)

We have many software timers but only one hardware timer. The whole trick is this: **the hardware timer should always wait for the software timer that expires first.** When it fires, we fire every software timer that is due, and then point the hardware timer at the next earliest one.

So we need just two things: a **min heap** (priority queue) to find the earliest software timer quickly, and one number, `hwExpiryTime`, that remembers when the hardware timer will fire.

No design pattern is needed here. Observer may look like a fit because timers "fire", but firing only means returning a list of ids, so there is nobody to notify. The real work is picking the right data structure.

## Modeling the Hardware Timer

We never call real hardware, so the hardware timer is just one variable:

- `hwExpiryTime`: the absolute time when the pending hardware timer expires.
- `-1` means the hardware timer is idle.

Setting the hardware timer at time `currentTimeMs` becomes:

```java
// Stands in for the real setHwTimer(relativeTimeoutMs) call
void setHwTimer(int currentTimeMs, int relativeTimeoutMs) {
    hwExpiryTime = currentTimeMs + relativeTimeoutMs;
}
```

Our `setHwTimer` also takes `currentTimeMs`, because it needs the current time to turn the relative timeout into an absolute time.

**Why store the absolute time and not the relative timeout?** The time left changes every millisecond, but the expiry time does not. With the expiry time stored, `getHwTimeLeft` is simply `hwExpiryTime - currentTimeMs`.

Replacing a pending hardware timer is also easy. We just overwrite `hwExpiryTime`. The old value is gone, so it never fires.

## Simple Solution: Keep All Timers in a List

The most direct idea is to keep the software timers in a plain list. Each timer is a small `SoftwareTimer` object with its `timerId` and its absolute `expiryTime`.

`addTimer` appends the new timer, then compares its expiry time with `hwExpiryTime`.

`handleHwTimer` does all the hard work. It scans the whole list to split the timers into expired and remaining. Then it sorts the expired ones and scans the remaining ones again to find the earliest.

```java
// Simple version: full scans on every interrupt
List<SoftwareTimer> expired = new ArrayList<>();
List<SoftwareTimer> remaining = new ArrayList<>();
for (SoftwareTimer timer : timers) {      // scan 1: split expired and remaining
    if (timer.expiryTime <= currentTimeMs) {
        expired.add(timer);
    } else {
        remaining.add(timer);
    }
}
sortByExpiryThenId(expired);              // the output order the problem asks for
timers = remaining;

int earliest = -1;
for (SoftwareTimer timer : timers) {      // scan 2: find the next timer for the hardware
    if (earliest == -1 || timer.expiryTime < earliest) {
        earliest = timer.expiryTime;
    }
}
// if a timer is left: setHwTimer(currentTimeMs, earliest - currentTimeMs)
```

This gives correct answers, but it is slow.

**The problem:** every interrupt scans all pending timers, even if only one of them fires.

Say 50,000 timers are added, each with a different expiry time. Then 50,000 interrupts follow, and each one scans up to 50,000 timers. That is only 100,000 calls, but more than a billion steps.

Look at what the interrupt really needs. It only cares about the earliest timers. It never needs the full order of all timers. It only needs to know **who is next**. That is exactly the job of a min heap.

## Better Solution: Min Heap (Priority Queue)

A min heap always keeps its smallest item on top.

- `peek()` shows the earliest timer in `O(1)`.
- `add()` and `poll()` take `O(log n)`.

We order the heap by `expiryTime`, and by smaller `timerId` when two timers expire at the same time. This one ordering does two jobs:

1. The top of the heap is always the timer the hardware should wait for.
2. Popping expired timers one by one gives them in exactly the order `handleHwTimer` must return. No extra sorting is needed.

**Why the `SoftwareTimer` class?** The heap needs both values of a timer together: `expiryTime` to order it, and `timerId` to report it when it fires. A tiny class keeps them side by side and reads better than an `int[]`.

### addTimer

1. Compute `expiryTime = currentTimeMs + timeoutMs` and push the timer into the heap.
2. If the hardware timer is idle, or the new timer expires **strictly earlier** than `hwExpiryTime`, call `setHwTimer(currentTimeMs, timeoutMs)` and return `timeoutMs`.
3. Otherwise return `-1`.

Because the check is strict, a timer that expires at the same moment as the hardware timer leaves it alone. Timer 5 in Example 2 shows this.

### handleHwTimer

1. The hardware timer has just fired, so mark it idle with `hwExpiryTime = -1`.
2. While the timer on top of the heap has `expiryTime <= currentTimeMs`, pop it and add its id to the result.
3. If timers are left, call `setHwTimer(currentTimeMs, earliest - currentTimeMs)`, where `earliest` is the expiry time on top of the heap.

### getHwTimeLeft

Return `-1` if the hardware timer is idle. Otherwise return `hwExpiryTime - currentTimeMs`.

**Why is no timer ever missed?** The earliest expiry time can only change in two places: in `addTimer`, when the new timer is the only one or expires earlier, and in `handleHwTimer`, when timers fire. We set the hardware timer in exactly those cases. So it always waits for the earliest pending software timer.

## Dry Run (Example 2)

Pending timers are listed as `(expiryTime, timerId)` in the order the heap pops them.

| Call | Pending timers after the call | hwExpiryTime | Returns |
|---|---|---|---|
| `addTimer(12, 100, 40)` | (140, 12) | 140 | `40` |
| `addTimer(5, 110, 30)` | (140, 5), (140, 12) | 140 | `-1` |
| `addTimer(8, 120, 50)` | (140, 5), (140, 12), (170, 8) | 140 | `-1` |
| `handleHwTimer(140)` | (170, 8) | 170 | `[5, 12]` |
| `addTimer(2, 150, 20)` | (170, 2), (170, 8) | 170 | `-1` |
| `getHwTimeLeft(160)` | (170, 2), (170, 8) | 170 | `10` |
| `handleHwTimer(170)` | empty | -1 | `[2, 8]` |
| `addTimer(4, 175, 5)` | (180, 4) | 180 | `5` |
| `getHwTimeLeft(178)` | (180, 4) | 180 | `2` |

At time 140, timers 5 and 12 are both due. They tie on expiry time, so the heap pops the smaller id first.

## Java Code

```java
import java.util.*;

public class TimerQueue {

    // Pending software timers. The heap keeps the timer that expires first on top.
    // If two timers expire at the same time, the smaller timerId comes first.
    PriorityQueue<SoftwareTimer> timers = new PriorityQueue<>((a, b) -> {
        if (a.expiryTime != b.expiryTime) {
            return Integer.compare(a.expiryTime, b.expiryTime);
        }
        return Integer.compare(a.timerId, b.timerId);
    });

    // Absolute time when the pending hardware timer expires. -1 means it is idle.
    int hwExpiryTime = -1;

    public TimerQueue() {
    }

    public int addTimer(int timerId, int currentTimeMs, int timeoutMs) {
        int expiryTime = currentTimeMs + timeoutMs;
        timers.add(new SoftwareTimer(timerId, expiryTime));

        // Touch the hardware timer only if it is idle or the new timer expires strictly earlier
        if (hwExpiryTime == -1 || expiryTime < hwExpiryTime) {
            setHwTimer(currentTimeMs, timeoutMs);
            return timeoutMs;
        }
        return -1;
    }

    public List<Integer> handleHwTimer(int currentTimeMs) {
        // The pending hardware timer just expired, so it is idle now
        hwExpiryTime = -1;

        // Pop every expired timer. The heap hands them out already sorted
        // by expiry time, then by smaller timerId.
        List<Integer> firedTimerIds = new ArrayList<>();
        while (!timers.isEmpty() && timers.peek().expiryTime <= currentTimeMs) {
            firedTimerIds.add(timers.poll().timerId);
        }

        // Point the hardware timer at the earliest remaining software timer
        if (!timers.isEmpty()) {
            setHwTimer(currentTimeMs, timers.peek().expiryTime - currentTimeMs);
        }
        return firedTimerIds;
    }

    public int getHwTimeLeft(int currentTimeMs) {
        if (hwExpiryTime == -1) {
            return -1;
        }
        return hwExpiryTime - currentTimeMs;
    }

    // Stands in for the real setHwTimer(relativeTimeoutMs) call.
    // We only remember the absolute time when the hardware timer will expire.
    void setHwTimer(int currentTimeMs, int relativeTimeoutMs) {
        hwExpiryTime = currentTimeMs + relativeTimeoutMs;
    }
}

class SoftwareTimer {
    int timerId;
    int expiryTime; // absolute time when this timer fires

    SoftwareTimer(int timerId, int expiryTime) {
        this.timerId = timerId;
        this.expiryTime = expiryTime;
    }
}
```

## Complexity

Let `n` be the number of pending timers.

- `addTimer`: `O(log n)` for one heap push.
- `handleHwTimer`: `O(k log n)`, where `k` is the number of timers that fire.
- `getHwTimeLeft`: `O(1)`.
- Space: `O(n)` for the heap.

Every timer is pushed once and popped once, so `N` calls cost `O(N log N)` in total.