# Search for an Element in a Stream Without Built-In Sets in Java

#### Problem Statement
[https://codezym.com/question/501-search-element-in-stream](https://codezym.com/question/501-search-element-in-stream)


## Core Idea

We are not allowed to use a built-in set, so we build a small one ourselves: a **hash set**.

A hash set keeps many small lists called **buckets**. A **hash function** turns every number into a bucket index, and the same number always gets the same index.

So to add or search a number, we look inside just one small bucket instead of the whole stream. That makes both `add` and `search` take `O(1)` time on average.


## Simple Solution: Keep Every Element in One List

The first idea is to store each element in a list as it arrives.

```java
// Every element that has arrived, in arrival order
List<Integer> elements = new ArrayList<>();

public void add(int element) {
    elements.add(element);
}

public boolean search(int element) {
    // contains() checks the elements one by one
    return elements.contains(element);
}
```

This gives the right answers, but `search` is slow.

`contains` compares the element with every stored element, one by one. If 50,000 different elements arrive and then 50,000 searches look for numbers that never arrived, each search checks all 50,000 elements. That is 2.5 billion checks, which is far too slow.

Duplicates make it worse, because the same number is stored again every time it arrives.


## Better Solution: Build Our Own Hash Set


### The Idea: Use the Number as an Index

Suppose every number is between 0 and 1,000. Then a boolean array `seen` of size 1,001 would be perfect. `add` sets `seen[element] = true` and `search` returns `seen[element]`. Both take `O(1)`, with no scanning at all.

Our numbers go from -1,000,000,000 to 1,000,000,000. That is over 2 billion possible values, and an array that big needs far too much memory.

But at most 100,000 numbers can ever arrive. So about 100,000 slots are enough, if we can squeeze every number into a small index. That is exactly what a hash function does.


### Step 1: Pick the Bucket With a Hash Function

We make `bucketCount` buckets and use the remainder as the bucket index:

`index = element mod bucketCount`

The remainder is always between 0 and `bucketCount - 1`, so it is always a valid index. The same number always gives the same remainder, so it always goes to the same bucket.

Negative numbers need a little care. In Java, `-4 % 11` is `-4`, which is not a valid index. `Math.floorMod(-4, 11)` is `7`, so we use `Math.floorMod`.


### Step 2: Let a Bucket Hold More Than One Number

Two different numbers can get the same index. With 11 buckets, both `-4` and `7` go to bucket 7. This is called a **collision**.

So each bucket is a small list, not a single true or false value. To search a number, we go to its bucket and check the numbers inside it.

This is why `buckets` is a list of lists. The outer list lets us jump straight to any bucket by its index in `O(1)`. Each inner list holds the few numbers that share that bucket.


### Step 3: Store Each Number Only Once

Before adding a number, we check if its bucket already has it. We add it only if it is not there.

This keeps every bucket short. Without the check, a number that arrives 50,000 times would leave 50,000 copies in its bucket. A search for any other number in that bucket would then check all 50,000 of them.


### Why 100,003 Buckets?

- **More buckets than numbers:** at most 100,000 numbers arrive, so on average each bucket holds about one number.
- **A prime number:** numbers like multiples of 1,000 still spread out evenly. With 100,000 buckets, all multiples of 1,000 would crowd into only 100 buckets, so those buckets would get long. With 100,003 buckets, they spread over all the buckets.


### Example 1, Step by Step

To keep it small, this walkthrough uses 11 buckets instead of 100,003. Each element goes to bucket `Math.floorMod(element, 11)`, so `15` goes to bucket 4, and `-4` and `7` both go to bucket 7.

| Call | Bucket | That bucket after the call | Returns |
|---|---|---|---|
| `add(15)` | 4 | `[15]` | |
| `add(-4)` | 7 | `[-4]` | |
| `search(15)` | 4 | `[15]` | `true` |
| `search(7)` | 7 | `[-4]` | `false` |
| `add(7)` | 7 | `[-4, 7]` | |
| `add(15)` | 4 | `[15]`, already there, so nothing changes | |
| `search(7)` | 7 | `[-4, 7]` | `true` |
| `search(-4)` | 7 | `[-4, 7]` | `true` |

The first `search(7)` returns `false` even though bucket 7 is not empty, because `7` is not inside it yet.


### Code

```java
import java.util.ArrayList;
import java.util.List;

public class StreamSearch {

    // A prime number a little bigger than the most elements that can arrive (100,000).
    // So on average each bucket holds about one element.
    int bucketCount = 100003;

    // buckets.get(i) holds every element whose bucket index is i
    List<List<Integer>> buckets = new ArrayList<>();

    public StreamSearch() {
        for (int i = 0; i < bucketCount; i++) {
            buckets.add(new ArrayList<>());
        }
    }

    public void add(int element) {
        List<Integer> bucket = getBucket(element);
        // Store each element only once, so buckets stay short
        if (!bucket.contains(element)) {
            bucket.add(element);
        }
    }

    public boolean search(int element) {
        // Only the element's own bucket can contain it
        return getBucket(element).contains(element);
    }

    /**
     * Hash function: picks the bucket for an element.
     * Math.floorMod always gives an index from 0 to bucketCount - 1,
     * even when the element is negative.
     */
    List<Integer> getBucket(int element) {
        int index = Math.floorMod(element, bucketCount);
        return buckets.get(index);
    }
}
```


### Complexity

- **`add`:** `O(1)` on average. Finding the bucket takes `O(1)`, and the bucket holds about one number.
- **`search`:** `O(1)` on average, for the same reason.
- **Worst case:** if many numbers land in the same bucket, a call can take `O(n)`. With a prime number of buckets, this is very unlikely for normal data.
- **Space:** `O(n + bucketCount)`, where `n` is the number of different elements.


## Follow Up: What If We Do Not Know the Stream Size?

Here we know at most 100,000 numbers arrive, so a fixed number of buckets works well.

If we did not know that, we would start with a few buckets and keep a count of the stored numbers. When there are more numbers than buckets, we create about twice as many buckets and move every number into its new bucket. We have to place every number again, because its index can change when `bucketCount` changes.

This is called **rehashing**. Built-in hash sets do it on their own as they grow.