# Longest Steady Temperature Stretch in Java


#### Problem Statement
[https://codezym.com/question/504-longest-steady-temperature-stretch](https://codezym.com/question/504-longest-steady-temperature-stretch)


A steady stretch is simply a group of equal readings that sit next to each other. So we can walk through the readings once, from left to right, and keep a running count of how long the current stretch is. The answer is the biggest count we see on the way.


We will start with a simple brute force idea, see why it is slow, and then improve it to this one pass solution.


## Solution 1: Brute Force


Treat every minute as a possible start of the longest stretch. From that minute, walk forward while the reading stays the same and count the minutes. Keep the biggest count.


```java
int longest = 0;
int n = temperatures.size();

for (int i = 0; i < n; i++) {
    // count how many minutes in a row match the reading at minute i
    int length = 0;
    while (i + length < n && temperatures.get(i + length).equals(temperatures.get(i))) {
        length++;
    }
    longest = Math.max(longest, length);
}
return longest;
```


### Why is it slow?

It counts the same minutes again and again. For `[-10, -10, -10, -10]`, it counts 4 minutes starting from minute 0, then 3 minutes from minute 1, then 2, then 1.


In the worst case all readings are equal, and the counts add up to about `n * n / 2` comparisons, which is `O(n^2)`. With 100,000 readings, that is around 5 billion steps. That is far too slow.


## Solution 2: One Pass With a Running Count


The fix is to stop counting from scratch. If minute `i` has the same reading as minute `i - 1`, then the stretch ending at minute `i` is just the stretch ending at minute `i - 1`, plus one more minute. We already know that length, so we only add 1.


So we walk forward once and keep two numbers:

- `current`: length of the stretch ending at the current minute.
- `longest`: the biggest `current` seen so far.


Both start at 1, because the first minute is a stretch of 1 by itself. If there are no readings at all, we return `0` right away.


For every next minute, compare its reading with the previous minute:

- **Same reading:** `current` goes up by 1.
- **Different reading:** a new stretch starts here, so `current` goes back to 1.


Then update `longest` if `current` is bigger.


### Dry Run (Example 4)

`temperatures = [-14, -14, -16, -14, -14, -14]`

| Minute | Reading | Same as previous? | current | longest |
|---|---|---|---|---|
| 0 | -14 | first minute | 1 | 1 |
| 1 | -14 | Yes | 2 | 2 |
| 2 | -16 | No | 1 | 2 |
| 3 | -14 | No | 1 | 2 |
| 4 | -14 | Yes | 2 | 2 |
| 5 | -14 | Yes | 3 | 3 |

The answer is `3`.


Notice two things here. Minute 3 starts a fresh count even though `-14` was seen before, because only back-to-back minutes count.


Also, the longest stretch ends at the very last minute. This is why we update `longest` at every minute, not only when the reading changes. Otherwise this last stretch would never be counted.


**Careful:** compare readings with `equals()`, not `==`. The list holds `Integer` objects, and `==` on two objects checks if they are the very same object, not if they hold the same number.


Java reuses `Integer` objects only for values from -128 to 127. So for readings like `-500` or `1000`, `==` can return `false` even when the numbers are equal.


### Java Code

```java
import java.util.List;

public class LongestSteadyTemperatureStretch {

    public LongestSteadyTemperatureStretch() {
    }

    /**
     * Walks through the readings once and keeps the length of the
     * steady stretch that ends at the current minute.
     */
    public int longestSteadyStretch(List<Integer> temperatures) {
        // No readings means no stretch
        if (temperatures == null || temperatures.isEmpty()) {
            return 0;
        }

        int longest = 1; // the first minute alone is a stretch of 1
        int current = 1; // length of the stretch ending at the current minute

        for (int i = 1; i < temperatures.size(); i++) {
            // equals() compares the numbers, == would compare Integer objects
            if (temperatures.get(i).equals(temperatures.get(i - 1))) {
                current++; // same as the previous minute: the stretch grows
            } else {
                current = 1; // reading changed: a new stretch starts here
            }
            longest = Math.max(longest, current);
        }

        return longest;
    }
}
```


### Complexity

- **Time:** `O(n)`. Each reading is looked at once.
- **Space:** `O(1)`. We only keep two counters.