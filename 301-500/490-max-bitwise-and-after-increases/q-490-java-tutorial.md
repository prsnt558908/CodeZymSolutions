# Maximum Bitwise AND of Chosen Capacities After Increases in Java

#### Problem Statement
[https://codezym.com/question/490-max-bitwise-and-after-increases](https://codezym.com/question/490-max-bitwise-and-after-increases)

We build the answer **one bit at a time, from the highest bit to the lowest**. A higher bit is worth more than all the lower bits put together. For example, `8` is bigger than `4 + 2 + 1`. So whenever we can afford a high bit, we take it.

For each bit we ask a simple yes or no question: can we raise `deploymentSize` capacities so that every one of them has this bit and all the bits we kept before, without going over the budget? If yes, the bit stays in the answer.

## The Main Idea: Check if a Target Fits

The AND of some numbers has a bit switched on only when **every** number has that bit switched on.

So instead of working with ANDs directly, we pick a number `target` and ask: can every chosen capacity have all the bits of `target` switched on? We say a value **contains** `target` when `(value & target) == target`.

If every chosen value contains `target`, their AND also contains `target`, so the AND is at least `target`. The best AND is itself a target we can reach. So **the biggest reachable target is the answer**.

To check one `target`:

1. For every capacity, find the smallest amount we must add so that it contains `target`. This is its **cost**.
2. Sort the costs and add up the `deploymentSize` smallest ones. Each cost depends only on its own capacity, so the cheapest ones are always the best pick.
3. If the sum is at most `budget`, the target is reachable.

We keep the costs in a plain `long[]` array. `long` is needed because `50,000` costs of up to about `2 * 10^9` each can add up to far more than an `int` can hold.

## Simple Solution: Try Every Target

The most direct idea is to try every target, from the biggest possible value down to `1`. To find a cost, we keep adding `1` until the value contains `target`.

```java
// Try every target, starting from the biggest possible AND
long maxCapacity = Collections.max(capacities);
for (long target = maxCapacity + budget; target >= 1; target--) {
    if (canReach(capacities, deploymentSize, budget, target)) {
        return (int) target;
    }
}
return 0;
```

```java
// Add 1 again and again until value contains all bits of target
long raiseCost(long value, long target) {
    long cost = 0;
    while ((value & target) != target) {
        value++;
        cost++;
    }
    return cost;
}
```

This gives correct answers, but it has two problems.

**Problem 1: Too many targets.** The biggest target is about `2 * 10^9`, so we may run billions of checks.

**Problem 2: Slow costs.** Adding `1` at a time can take about `10^9` steps for a single capacity.

## Better Solution: Build the Answer Bit by Bit

### Fix 1: Find Each Cost in One Step

We want the smallest number `raised` that is at least `value` and contains `target`.

If `value` already contains `target`, the cost is `0`. Otherwise, find the bits that `target` needs but `value` does not have: `missing = target & ~value`. Take the **highest** of them and call it `highBit`.

Now we build `raised` in three parts:

1. **Bits above `highBit`:** keep them exactly as they are in `value`. Since `highBit` is the highest missing bit, these bits already have everything `target` needs.
2. **`highBit` itself:** switch it on, because `target` needs it.
3. **Bits below `highBit`:** switching on `highBit` has already made the number bigger than `value`. So here we switch on only the bits that `target` needs and nothing else. This keeps `raised` as small as possible.

For example, take `value = 9 (1001)` and `target = 12 (1100)`. The highest missing bit is bit 2. Keep bit 3, switch on bit 2, and no lower bits are needed. So `raised = 1100 = 12` and the cost is `3`.

### Fix 2: Decide One Bit at a Time

We do not need to try every target. We keep a number `answer` that holds the bits we have locked in so far, starting from `0`. Then we go from bit 30 down to bit 0:

1. Try `candidate = answer | (1 << bit)`.
2. If `candidate` is reachable, lock the bit in: `answer = candidate`.
3. If not, leave the bit off and move to the next bit.

Locking a reachable bit is always safe, because a higher bit beats all the lower bits together. And if a candidate is not reachable, this bit can never be on together with the bits we already locked, so it has to stay off.

Every check starts again from the original capacities. Two checks may pick different capacities, and that is fine.

We start from bit 30 because the AND is never bigger than a chosen capacity, and a chosen capacity is at most `10^9 + 10^9 = 2 * 10^9`, which is below `2^31`. So we need only 31 checks instead of billions.

### Dry Run

Example 1: `capacities = [5, 9, 12]`, `deploymentSize = 2`, `budget = 4`.

Bits 30 down to 5 all fail, because reaching even `32` costs far more than `4`.

| Bit | Candidate | Costs for 5, 9, 12 | 2 smallest | Reachable? | `answer` |
|---|---|---|---|---|---|
| 4 | 16 (10000) | 11, 7, 4 | 4 + 7 = 11 | No | 0 |
| 3 | 8 (1000) | 3, 0, 0 | 0 + 0 = 0 | Yes | 8 |
| 2 | 12 (1100) | 7, 3, 0 | 0 + 3 = 3 | Yes | 12 |
| 1 | 14 (1110) | 9, 5, 2 | 2 + 5 = 7 | No | 12 |
| 0 | 13 (1101) | 8, 4, 1 | 1 + 4 = 5 | No | 12 |

The answer is `12`.

## Java Code

```java
import java.util.*;

public class MaximumBitwiseAndOfChosenCapacitiesAfterIncreases {
    public MaximumBitwiseAndOfChosenCapacitiesAfterIncreases() {
    }

    /**
     * Builds the answer one bit at a time, from the highest bit to the lowest.
     * A bit is kept only if some deploymentSize capacities can contain
     * all the bits kept so far plus this bit, within the budget.
     */
    public int maxChosenAnd(List<Integer> capacities, int deploymentSize, int budget) {
        long answer = 0;

        // Every chosen capacity is at most 10^9 + 10^9, which is below 2^31.
        // So the answer can never use a bit higher than bit 30.
        for (int bit = 30; bit >= 0; bit--) {
            long candidate = answer | (1L << bit);
            if (canReach(capacities, deploymentSize, budget, candidate)) {
                answer = candidate;
            }
        }
        return (int) answer;
    }

    /**
     * Returns true if deploymentSize capacities can be raised so that each one
     * contains all the bits of target, with a total increase of at most budget.
     */
    boolean canReach(List<Integer> capacities, int deploymentSize, int budget, long target) {
        int n = capacities.size();
        long[] costs = new long[n];
        for (int i = 0; i < n; i++) {
            costs[i] = raiseCost(capacities.get(i), target);
        }

        // Use the cheapest capacities first.
        Arrays.sort(costs);

        // long, because many large costs can add up beyond the int range
        long total = 0;
        for (int i = 0; i < deploymentSize; i++) {
            total += costs[i];
            if (total > budget) {
                return false;
            }
        }
        return true;
    }

    /**
     * Smallest amount we must add to value so that it contains all the bits of target.
     */
    long raiseCost(long value, long target) {
        // Bits that target needs but value does not have.
        long missing = target & ~value;
        if (missing == 0) {
            return 0;
        }

        // The highest missing bit, for example 0b0100.
        long highBit = Long.highestOneBit(missing);

        // Keep the bits of value that are above highBit.
        // (highBit * 2 - 1) has highBit and every bit below it switched on.
        long upper = value & ~(highBit * 2 - 1);

        // Below highBit, switch on only the bits that target needs.
        long lower = target & (highBit - 1);

        long raised = upper | highBit | lower;
        return raised - value;
    }
}
```

## Complexity

- **Time:** `O(31 * n log n)`. For each of the 31 bits, we find `n` costs in constant time each and sort them.
- **Space:** `O(n)` for the costs array.