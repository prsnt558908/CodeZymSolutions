# Design Job Scheduler with Waiting Queue in Python

#### Problem Statement
[https://codezym.com/question/487-job-scheduler-waiting-queue](https://codezym.com/question/487-job-scheduler-waiting-queue)

This problem is a small simulation. No real clock runs in the background. Every method call tells us the current time, so before doing any work we **catch up**: we replay every job finish and job start that should have happened since the last call, in the right order.

To make catching up fast, we jump straight from one event to the next instead of moving one second at a time. We also keep waiting jobs, free machines and running jobs in min heaps, so the next job, the next machine and the next finishing job are always on top.

No design pattern is needed here. A job only moves through four simple states, so an enum is enough. The real work is picking the right data structures.

## Simple Solution: Move the Clock One Second at a Time

The most direct idea is to remember the time of the last call. When a new call comes at time `t`, we walk through every second in between. At each second we finish the jobs that end now, then start waiting jobs on free machines.

```python
# Simple version: walk the clock forward one second at a time
def catchUpTo(self, t):
    for time in range(self.lastTime + 1, t + 1):
        # 1. finish every job that ends at this second (plain list scan)
        for job in self.runningJobs:
            if job.endTime == time:
                job.status = JobStatus.COMPLETED
                self.freeMachines.append(job.machineId)
        self.runningJobs = [j for j in self.runningJobs
                            if j.status != JobStatus.COMPLETED]

        # 2. scan all waiting jobs for the best eligible one,
        #    scan all machines for the smallest free one, repeat
        self.startEligibleJobs(time)
    self.lastTime = t
```

This gives correct answers, but it has two problems.

**Problem 1: Huge time jumps.** Time can go up to `10^12` seconds. One call can jump from time `0` to time `10^12`, and this loop would practically never end.

**Problem 2: Scanning lists.** Every step scans all jobs and all machines. With up to `100,000` jobs this is far too slow.

## Better Solution: Jump From Event to Event

### Fix 1: Only Two Kinds of Moments Matter

Between two calls, the scheduler can only change at two kinds of moments:

1. **A running job finishes.** This happens at its end time and frees a machine.
2. **A waiting job reaches its scheduled time while a machine is free.** Now it can start.

Between these moments nothing changes, so there is nothing to do.

A waiting job that reaches its scheduled time while every machine is busy also changes nothing. It keeps waiting until some job finishes, and that finish is already a moment of type 1.

So we find the earliest such moment, jump to it, handle it, and repeat. We stop when the next moment is after the time of the current call.

### Fix 2: Keep Everything in Min Heaps

At every moment we need three answers quickly. Each one gets its own min heap (a plain list used with `heapq`).

| Question | Data structure | Ordered by |
|---|---|---|
| Which running job finishes first? | `runningJobs`: heap of `(endTime, jobId)` | end time |
| Which waiting job starts next? | `waitingJobs`: heap of `(scheduledTime, utf16Key(jobId), jobId)` | scheduled time, then job id |
| Which machine does it get? | `freeMachines`: heap of `(utf16Key(machineId), machineId)` | machine id |

We also keep a dict `jobs` with every job ever accepted. It answers status queries and rejects repeated job ids.

**Why tuples?** Python compares tuples item by item. So a waiting entry is ordered by scheduled time first and job id second, which is exactly the rule from the statement. The plain id is kept as the last item, so we can find the job or machine again.

**Why `utf16Key()`?** The statement says ids are compared with Java's `String.compareTo`, which compares UTF-16 code units. Python compares strings by Unicode code points. The two orders agree for most ids, but not for characters like emoji.

For example, `'😀'` is code point `0x1F600`, so plain Python puts it after `''`. In UTF-16 it is stored as `0xD83D 0xDE00`, and `0xD83D` is smaller than `0xE000`, so the required order puts `'😀'` first. `utf16Key()` turns an id into its UTF-16 bytes, and comparing those bytes gives exactly the required order.

**How do we cancel a job inside a heap?** A heap can only remove its top quickly. So `cancelJob` only marks the job as `CANCELLED` and leaves its entry in the heap. Whenever we look at the top, `firstWaitingJob()` first throws away entries whose job is no longer queued.

This trick is often called lazy deletion. Each cancelled entry is thrown away only once, so it stays cheap.

**Why is the first waiting job enough?** The top of the heap always has the earliest scheduled time. If the top job is not eligible yet, no job is. If it is eligible, it is exactly the job the rules ask for: earliest scheduled time, then smallest id.

**Why does `Job` store `machineId` and `endTime`?** The end time tells the heap when the job finishes. The machine id stays with the job forever, so a completed job still reports its machine even after that machine runs other jobs.

### The Catch-Up Loop

Every public method first calls `catchUpTo(currentTimeInSeconds)`.

```python
def catchUpTo(self, t: int) -> None:
    while True:
        # next moment when something changes
        nextTime = float("inf")
        if self.runningJobs:
            nextTime = self.runningJobs[0][0]
        # a waiting job can start at its scheduled time only if a machine is free
        first = self.firstWaitingJob()
        if self.freeMachines and first is not None:
            nextTime = min(nextTime, first.scheduledTime)
        if nextTime > t:
            break

        # step 1: finish every job ending at nextTime and free its machine
        while self.runningJobs and self.runningJobs[0][0] <= nextTime:
            _, doneId = heapq.heappop(self.runningJobs)
            done = self.jobs[doneId]
            done.status = JobStatus.COMPLETED
            heapq.heappush(self.freeMachines,
                           (utf16Key(done.machineId), done.machineId))
        # step 2: give free machines to eligible waiting jobs
        self.startEligibleJobs(nextTime)
```

- `nextTime` is the earliest of the two kinds of moments from Fix 1. The waiting job only counts when a machine is free.
- At `nextTime` we **first finish jobs, then start jobs**, exactly as the statement asks. This is why a machine freed at time `8` can start a new job at the same time `8`.
- `startEligibleJobs(t)` keeps pairing the first waiting job with the smallest free machine while that job is eligible.
- After any call, a free machine and an eligible waiting job never exist together, because `startEligibleJobs` would have paired them. So `nextTime` never points to the past.
- After catching up, the requested operation runs. So it always sees the scheduler exactly as it is at its own time.

`scheduleJob` pushes the new job into the waiting heap and calls `startEligibleJobs(currentTimeInSeconds)` once more. If the job is eligible and a machine is free, it starts right away.

**Why is this fast?** Every round of the loop finishes at least one job or starts at least one job. Each job starts once and finishes once, so across all calls the loop does at most two rounds of work per job, no matter how big the time jumps are.

### Example 1 Step by Step

Machines `node-9` and `node-2`. Jobs `zip` (time 4, runs 6s), `check` (time 4, runs 4s) and `mail` (time 5, runs 3s) are all submitted at time 0.

| Time | What happens |
|---|---|
| 4 | `check` and `zip` become eligible. `check` wins the id tie and gets the smallest machine `node-2`. `zip` gets `node-9`. |
| 5 | `mail` becomes eligible, but no machine is free. Not an event, so we skip it. |
| 8 | `check` finishes and frees `node-2`. Then `mail` starts on `node-2` and will end at 11. |
| 10 | `zip` finishes. |
| 11 | `mail` finishes. |

At time 6, catching up replays only time 4, because the next event (time 8) is after 6. So `mail` is still `QUEUED`.

### Tricky Cases

- **Past scheduled time.** In Example 2, `refresh` has scheduled time 1 but arrives at time 7. It only enters the waiting heap at time 7, so it can never start earlier. For ordering we still use its scheduled time 1.
- **Cancel at the start time.** Catch-up runs before the cancel, so a job that starts at that exact time is already `RUNNING` and `cancelJob` returns `False`. In Example 2, `refresh` starts at its submission time 7, so cancelling it at time 7 fails.
- **Repeated job id.** The `jobs` dict never forgets a job, even after it completes or is cancelled. So a repeated id is always rejected.

## Why No Design Pattern?

**State pattern** sounds like a good fit, because a job has states: `QUEUED`, `RUNNING`, `COMPLETED`, `CANCELLED`. But a job decides nothing by itself. The scheduler decides when it starts and finishes.

The only rule that depends on the state is "cancel works only for a queued job", which is a single `if` check. Four state classes for one `if` would make the code longer, not clearer.

**Strategy pattern** could make the selection rules swappable, for example "shortest job first". But the rules here are fixed. The tuple we push into the waiting heap already holds the job selection rule, and it is the one place to change if the rules ever change.

## Python Code

```python
import heapq
from enum import Enum
from typing import List, Optional


def utf16Key(s: str) -> bytes:
    """Sort key for job and machine ids.
    Ids must be ordered by their UTF-16 code units, and comparing
    UTF-16 bytes gives exactly that order. "surrogatepass" also
    accepts unpaired surrogate characters."""
    return s.encode("utf-16-be", "surrogatepass")


class JobStatus(Enum):
    """Life cycle of a job:
    QUEUED -> RUNNING -> COMPLETED, or QUEUED -> CANCELLED."""
    QUEUED = "QUEUED"
    RUNNING = "RUNNING"
    COMPLETED = "COMPLETED"
    CANCELLED = "CANCELLED"


class Job:
    """Everything we know about one job."""

    def __init__(self, id: str, scheduledTime: int, duration: int):
        self.id = id
        self.scheduledTime = scheduledTime
        self.duration = duration
        self.status = JobStatus.QUEUED
        self.machineId = None  # set when the job starts
        self.endTime = 0       # set when the job starts


class JobScheduler:

    def __init__(self, machineIds: List[str]):
        # every accepted job, so status queries work for all of them
        self.jobs = {}
        # min heap of (scheduledTime, utf16Key(jobId), jobId), best waiting job on top.
        # a cancelled job stays inside until it reaches the top
        self.waitingJobs = []
        # min heap of (endTime, jobId), the job that finishes first on top
        self.runningJobs = []
        # min heap of (utf16Key(machineId), machineId), smallest free machine on top
        self.freeMachines = [(utf16Key(m), m) for m in machineIds]
        heapq.heapify(self.freeMachines)

    def scheduleJob(self, jobId: str, scheduledTimeInSeconds: int,
                    durationInSeconds: int, currentTimeInSeconds: int) -> bool:
        self.catchUpTo(currentTimeInSeconds)
        if jobId in self.jobs:
            return False
        self.jobs[jobId] = Job(jobId, scheduledTimeInSeconds, durationInSeconds)
        heapq.heappush(self.waitingJobs,
                       (scheduledTimeInSeconds, utf16Key(jobId), jobId))
        # the new job starts right now if it is eligible and a machine is free
        self.startEligibleJobs(currentTimeInSeconds)
        return True

    def cancelJob(self, jobId: str, currentTimeInSeconds: int) -> bool:
        self.catchUpTo(currentTimeInSeconds)
        job = self.jobs.get(jobId)
        if job is None or job.status != JobStatus.QUEUED:
            return False
        # only mark it here, firstWaitingJob() drops it from the heap later
        job.status = JobStatus.CANCELLED
        return True

    def getJobStatus(self, jobId: str, currentTimeInSeconds: int) -> str:
        self.catchUpTo(currentTimeInSeconds)
        job = self.jobs.get(jobId)
        if job is None:
            return "UNKNOWN"
        if job.status in (JobStatus.RUNNING, JobStatus.COMPLETED):
            return job.status.value + "," + job.machineId
        return job.status.value

    def firstWaitingJob(self) -> Optional[Job]:
        """Returns the best waiting job, or None.
        Cancelled jobs found on top of the heap are thrown away first."""
        while self.waitingJobs:
            jobId = self.waitingJobs[0][2]
            if self.jobs[jobId].status == JobStatus.QUEUED:
                return self.jobs[jobId]
            heapq.heappop(self.waitingJobs)
        return None

    def catchUpTo(self, t: int) -> None:
        """Replays every job completion and job start that happens
        at or before time t, in the order they happen."""
        while True:
            # next moment when something changes
            nextTime = float("inf")
            if self.runningJobs:
                nextTime = self.runningJobs[0][0]
            # a waiting job can start at its scheduled time only if a machine is free
            first = self.firstWaitingJob()
            if self.freeMachines and first is not None:
                nextTime = min(nextTime, first.scheduledTime)
            if nextTime > t:
                break

            # step 1: finish every job ending at nextTime and free its machine
            while self.runningJobs and self.runningJobs[0][0] <= nextTime:
                _, doneId = heapq.heappop(self.runningJobs)
                done = self.jobs[doneId]
                done.status = JobStatus.COMPLETED
                heapq.heappush(self.freeMachines,
                               (utf16Key(done.machineId), done.machineId))
            # step 2: give free machines to eligible waiting jobs
            self.startEligibleJobs(nextTime)

    def startEligibleJobs(self, t: int) -> None:
        """At time t, keeps pairing the best eligible waiting job
        with the smallest free machine."""
        while self.freeMachines:
            job = self.firstWaitingJob()
            if job is None or job.scheduledTime > t:
                break
            heapq.heappop(self.waitingJobs)
            _, machineId = heapq.heappop(self.freeMachines)
            job.status = JobStatus.RUNNING
            job.machineId = machineId
            job.endTime = t + job.duration
            heapq.heappush(self.runningJobs, (job.endTime, job.id))
```

## Complexity

Let `n` be the number of jobs and `m` the number of machines.

- **Time:** each job starts once and finishes once, and each of these steps costs `O(log n + log m)`. A cancelled entry is thrown away once, for `O(log n)`. Every method also does a few dict and heap operations, which cost `O(log n)`. Building the machine heap costs `O(m)`.
- **Space:** `O(n + m)` for the jobs and the machines.