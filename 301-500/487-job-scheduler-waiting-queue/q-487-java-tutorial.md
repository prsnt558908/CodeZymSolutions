# Design Job Scheduler with Waiting Queue in Java

#### Problem Statement
[https://codezym.com/question/487-job-scheduler-waiting-queue](https://codezym.com/question/487-job-scheduler-waiting-queue)

This problem is a small simulation. No real clock runs in the background. Every method call tells us the current time, so before doing any work we **catch up**: we replay every job finish and job start that should have happened since the last call, in the right order.

To make catching up fast, we jump straight from one event to the next instead of moving one second at a time. We also keep waiting jobs, free machines and running jobs in sorted structures, so the next job, the next machine and the next finishing job are always on top.

No design pattern is needed here. A job only moves through four simple states, so an enum is enough. The real work is picking the right data structures.

## Simple Solution: Move the Clock One Second at a Time

The most direct idea is to remember the time of the last call. When a new call comes at time `t`, we walk through every second in between. At each second we finish the jobs that end now, then start waiting jobs on free machines.

```java
// Simple version: walk the clock forward one second at a time
void catchUpTo(long t) {
    for (long time = lastTime + 1; time <= t; time++) {
        // 1. finish every job that ends at this second (plain list scan)
        for (Job job : runningJobs) {
            if (job.endTime == time) {
                job.status = JobStatus.COMPLETED;
                freeMachines.add(job.machineId);
            }
        }
        runningJobs.removeIf(job -> job.status == JobStatus.COMPLETED);

        // 2. scan all waiting jobs for the best eligible one,
        //    scan all machines for the smallest free one, repeat
        startEligibleJobs(time);
    }
    lastTime = t;
}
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

### Fix 2: Keep Everything Sorted

At every moment we need three answers quickly. Each one gets its own data structure.

| Question | Data structure | Ordered by |
|---|---|---|
| Which running job finishes first? | `PriorityQueue<Job> runningJobs` (min heap) | end time |
| Which waiting job starts next? | `TreeSet<Job> waitingJobs` (sorted set) | scheduled time, then job id |
| Which machine does it get? | `TreeSet<String> freeMachines` (sorted set) | machine id |

We also keep `Map<String, Job> jobs` with every job ever accepted. It answers status queries and rejects repeated job ids.

**Why a sorted set for waiting jobs?** A cancelled job must leave the queue. A sorted set can remove any job quickly, while a heap can only remove its top quickly.

**Why is the first waiting job enough?** The set is sorted by scheduled time, so jobs whose time has come always sit at the front. If the first job is not eligible yet, no job is. If it is eligible, it is exactly the job the rules ask for: earliest scheduled time, then smallest id.

**Why does `Job` store `machineId` and `endTime`?** The end time tells the heap when the job finishes. The machine id stays with the job forever, so a completed job still reports its machine even after that machine runs other jobs.

### The Catch-Up Loop

Every public method first calls `catchUpTo(currentTimeInSeconds)`.

```java
void catchUpTo(long t) {
    while (true) {
        // next moment when something changes
        long nextTime = Long.MAX_VALUE;
        if (!runningJobs.isEmpty()) {
            nextTime = runningJobs.peek().endTime;
        }
        // a waiting job can start at its scheduled time only if a machine is free
        if (!freeMachines.isEmpty() && !waitingJobs.isEmpty()) {
            nextTime = Math.min(nextTime, waitingJobs.first().scheduledTime);
        }
        if (nextTime > t) {
            break;
        }

        // step 1: finish every job ending at nextTime and free its machine
        while (!runningJobs.isEmpty() && runningJobs.peek().endTime <= nextTime) {
            Job done = runningJobs.poll();
            done.status = JobStatus.COMPLETED;
            freeMachines.add(done.machineId);
        }
        // step 2: give free machines to eligible waiting jobs
        startEligibleJobs(nextTime);
    }
}
```

- `nextTime` is the earliest of the two kinds of moments from Fix 1. The waiting job only counts when a machine is free.
- At `nextTime` we **first finish jobs, then start jobs**, exactly as the statement asks. This is why a machine freed at time `8` can start a new job at the same time `8`.
- `startEligibleJobs(t)` keeps pairing the first waiting job with the first free machine while that job is eligible.
- After any call, a free machine and an eligible waiting job never exist together, because `startEligibleJobs` would have paired them. So `nextTime` never points to the past.
- After catching up, the requested operation runs. So it always sees the scheduler exactly as it is at its own time.

`scheduleJob` adds the new job to the waiting set and calls `startEligibleJobs(currentTimeInSeconds)` once more. If the job is eligible and a machine is free, it starts right away.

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

- **Past scheduled time.** In Example 2, `refresh` has scheduled time 1 but arrives at time 7. It only enters the waiting set at time 7, so it can never start earlier. For ordering we still use its scheduled time 1.
- **Cancel at the start time.** Catch-up runs before the cancel, so a job that starts at that exact time is already `RUNNING` and `cancelJob` returns `false`. In Example 2, `refresh` starts at its submission time 7, so cancelling it at time 7 fails.
- **Repeated job id.** The `jobs` map never forgets a job, even after it completes or is cancelled. So a repeated id is always rejected.

## Why No Design Pattern?

**State pattern** sounds like a good fit, because a job has states: `QUEUED`, `RUNNING`, `COMPLETED`, `CANCELLED`. But a job decides nothing by itself. The scheduler decides when it starts and finishes.

The only rule that depends on the state is "cancel works only for a queued job", which is a single `if` check. Four state classes for one `if` would make the code longer, not clearer.

**Strategy pattern** could make the selection rules swappable, for example "shortest job first". But the rules here are fixed. The comparator we give to the waiting set already holds the job selection rule in a few lines, and it is the one place to change if the rules ever change.

## Java Code

```java
import java.util.*;

/**
 * Life cycle of a job:
 * QUEUED -> RUNNING -> COMPLETED, or QUEUED -> CANCELLED.
 */
enum JobStatus {
    QUEUED, RUNNING, COMPLETED, CANCELLED
}

/**
 * Everything we know about one job.
 */
class Job {
    String id;
    long scheduledTime;
    long duration;
    JobStatus status = JobStatus.QUEUED;
    String machineId = null; // set when the job starts
    long endTime = 0;        // set when the job starts

    Job(String id, long scheduledTime, long duration) {
        this.id = id;
        this.scheduledTime = scheduledTime;
        this.duration = duration;
    }
}

public class JobScheduler {

    // every accepted job, so status queries work for all of them
    Map<String, Job> jobs = new HashMap<>();

    // queued jobs, best job first: earliest scheduled time, then smallest job id
    TreeSet<Job> waitingJobs = new TreeSet<>((a, b) -> {
        if (a.scheduledTime != b.scheduledTime) {
            return Long.compare(a.scheduledTime, b.scheduledTime);
        }
        return a.id.compareTo(b.id);
    });

    // running jobs, the job that finishes first is on top
    PriorityQueue<Job> runningJobs = new PriorityQueue<>(
            (a, b) -> Long.compare(a.endTime, b.endTime));

    // free machines, smallest machine id first
    TreeSet<String> freeMachines = new TreeSet<>();

    public JobScheduler(List<String> machineIds) {
        freeMachines.addAll(machineIds);
    }

    public boolean scheduleJob(String jobId, long scheduledTimeInSeconds,
                               long durationInSeconds, long currentTimeInSeconds) {
        catchUpTo(currentTimeInSeconds);
        if (jobs.containsKey(jobId)) {
            return false;
        }
        Job job = new Job(jobId, scheduledTimeInSeconds, durationInSeconds);
        jobs.put(jobId, job);
        waitingJobs.add(job);
        // the new job starts right now if it is eligible and a machine is free
        startEligibleJobs(currentTimeInSeconds);
        return true;
    }

    public boolean cancelJob(String jobId, long currentTimeInSeconds) {
        catchUpTo(currentTimeInSeconds);
        Job job = jobs.get(jobId);
        if (job == null || job.status != JobStatus.QUEUED) {
            return false;
        }
        waitingJobs.remove(job);
        job.status = JobStatus.CANCELLED;
        return true;
    }

    public String getJobStatus(String jobId, long currentTimeInSeconds) {
        catchUpTo(currentTimeInSeconds);
        Job job = jobs.get(jobId);
        if (job == null) {
            return "UNKNOWN";
        }
        if (job.status == JobStatus.RUNNING || job.status == JobStatus.COMPLETED) {
            return job.status + "," + job.machineId;
        }
        return job.status.toString();
    }

    /**
     * Replays every job completion and job start that happens
     * at or before time t, in the order they happen.
     */
    void catchUpTo(long t) {
        while (true) {
            // next moment when something changes
            long nextTime = Long.MAX_VALUE;
            if (!runningJobs.isEmpty()) {
                nextTime = runningJobs.peek().endTime;
            }
            // a waiting job can start at its scheduled time only if a machine is free
            if (!freeMachines.isEmpty() && !waitingJobs.isEmpty()) {
                nextTime = Math.min(nextTime, waitingJobs.first().scheduledTime);
            }
            if (nextTime > t) {
                break;
            }

            // step 1: finish every job ending at nextTime and free its machine
            while (!runningJobs.isEmpty() && runningJobs.peek().endTime <= nextTime) {
                Job done = runningJobs.poll();
                done.status = JobStatus.COMPLETED;
                freeMachines.add(done.machineId);
            }
            // step 2: give free machines to eligible waiting jobs
            startEligibleJobs(nextTime);
        }
    }

    /**
     * At time t, keeps pairing the best eligible waiting job
     * with the smallest free machine.
     */
    void startEligibleJobs(long t) {
        while (!freeMachines.isEmpty() && !waitingJobs.isEmpty()
                && waitingJobs.first().scheduledTime <= t) {
            Job job = waitingJobs.pollFirst();
            job.status = JobStatus.RUNNING;
            job.machineId = freeMachines.pollFirst();
            job.endTime = t + job.duration;
            runningJobs.add(job);
        }
    }
}
```

## Complexity

Let `n` be the number of jobs and `m` the number of machines.

- **Time:** each job starts once and finishes once, and each of these steps costs `O(log n + log m)`. Every method also does a few map and sorted set operations, which cost `O(log n)`. Building the machine set costs `O(m log m)`.
- **Space:** `O(n + m)` for the jobs and the machines.