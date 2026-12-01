# Check Whether URLs Are Linked Through Referrer Logs in Java

#### Problem Statement
[https://codezym.com/question/495-linked-urls-referrer-logs](https://codezym.com/question/495-linked-urls-referrer-logs)

Think of every URL as a point, and every log entry with a referrer as a one-way arrow from `referrer` to `url`. All these arrows together form a **directed graph**, which is simply a graph where every link has a direction.

The question "is `a` linked to `b`?" then becomes: if we start at `a` and keep following arrows, do we ever reach `b`?

So the solution has two parts. In the constructor, we read the logs once and store, for every URL, the URLs it links to.

In `areURLsLinked`, we run a **breadth-first search (BFS)** from `a`. BFS checks the URLs one link away first, then two links away, and so on. We stop as soon as we reach `b`, and we remember the URLs we have already seen, so cycles and self links can never trap us in a loop.


## Basic Solution: Scan All the Logs Again and Again

The most direct idea is to keep every link in one list, in the same order as the logs.

To answer a query, we keep a set `reached` that starts with just `a`. Then we scan the whole list. Whenever a link starts at a reached URL, the URL it leads to is reached too. We keep scanning until a full pass adds nothing new.

```java
// Every link as {referrer, url}, in the same order as the logs
List<String[]> allLinks = new ArrayList<>();

public UrlLinkChecker(List<String> logs) {
    for (String log : logs) {
        String[] parts = log.split(",");
        if (!parts[1].equals("-")) {
            allLinks.add(new String[] {parts[1], parts[0]});
        }
    }
}

public boolean areURLsLinked(String a, String b) {
    Set<String> reached = new HashSet<>();
    reached.add(a);

    boolean changed = true;
    while (changed) {
        changed = false;
        for (String[] link : allLinks) {
            // link[0] is the referrer, link[1] is the url it leads to
            if (reached.contains(link[0]) && !reached.contains(link[1])) {
                reached.add(link[1]);
                changed = true;
            }
        }
    }
    return reached.contains(b);
}
```

This gives the right answer, but it is slow. We have no quick way to ask "which links start at this URL?", so every pass checks all the links, even the ones that have nothing to do with the URLs we just reached.

Take a long chain `/p0 → /p1 → ... → /p10000`, where the logs list the links from the end of the chain back to the start. Now each pass finds just one new URL. That is about `10,000` passes over `10,000` links, or `10^8` checks for a single query. With up to `1,000` queries, this is far too slow.


## Better Solution: Store the Links in a Map and Use BFS

The fix is to group the links by the URL they start from. We build this map once, in the constructor:

```java
Map<String, Set<String>> links = new HashMap<>();
```

The key is a URL. The value is the set of URLs we can reach from it by following one link. Now, from any URL, we can jump straight to the URLs it links to, without scanning the logs.

Why a `Set` and not a `List`? The logs can repeat an entry, like `"/menu,/home"` in Example 1. A set keeps each link only once.

Then `areURLsLinked(a, b)` is a normal BFS:

1. Put `a` in a queue and mark it as visited.
2. Take the next URL out of the queue and look at every URL it links to.
3. If one of them is `b`, return `true`.
4. Otherwise, add each one that is not visited yet to the queue, and mark it as visited.
5. If the queue becomes empty, `b` cannot be reached, so return `false`.

The `visited` set is what protects us from cycles. In Example 1, `/home → /menu → /order → /home` is a cycle. Without `visited`, BFS would go around it forever. A self link like `/blog → /blog` is just a cycle of length one, so it is handled the same way.

We use a queue instead of recursion on purpose. A chain of `10,000` links would need recursion `10,000` calls deep, which can overflow the stack.

A URL that never appears in the logs has no entry in the map, so its BFS ends right away and we return `false`.

```java
public UrlLinkChecker(List<String> logs) {
    for (String log : logs) {
        String[] parts = log.split(",");
        String url = parts[0];
        String referrer = parts[1];

        // "-" means the page was opened directly, so there is no link
        if (referrer.equals("-")) {
            continue;
        }
        if (!links.containsKey(referrer)) {
            links.put(referrer, new HashSet<>());
        }
        links.get(referrer).add(url);
    }
}

public boolean areURLsLinked(String a, String b) {
    Set<String> visited = new HashSet<>();
    Queue<String> queue = new LinkedList<>();
    visited.add(a);
    queue.add(a);

    while (!queue.isEmpty()) {
        String current = queue.poll();
        // A URL with no outgoing links gives an empty set
        for (String nextUrl : links.getOrDefault(current, new HashSet<>())) {
            if (nextUrl.equals(b)) {
                return true;
            }
            if (!visited.contains(nextUrl)) {
                visited.add(nextUrl);
                queue.add(nextUrl);
            }
        }
    }
    return false;
}
```

### Dry Run

Example 1, `areURLsLinked("/order", "/menu")`:

- Queue: `[/order]`. Visited: `{/order}`.
- Take `/order`. It links to `/home`, which is not `/menu`, so add it. Queue: `[/home]`.
- Take `/home`. It links to `/menu`, which is `b`. Return `true`.

Example 1, `areURLsLinked("/menu", "/faq")`:

- BFS visits `/menu`, then `/order`, then `/home`.
- `/home` links back to `/menu`, which is already visited, so it is not added again.
- The queue is now empty and we never saw `/faq`. Return `false`.


## Final Solution: Give Every URL a Number

The BFS above is already fast enough on paper. But in the worst case, each of the `1,000` queries walks through all `10,000` links, so the `visited` set is checked and updated about `10^7` times. Making each of those steps cheaper really pays off.

A `HashSet<String>` does several steps for each check: it works out where the string should be stored, compares strings, and creates a new entry object for every URL it adds. Reading one slot of a `boolean[]` array is a single step.

So we give every URL a number the first time we see it: `0`, `1`, `2` and so on.

- `ids` maps a URL to its number.
- `links` is a list where `links.get(i)` is the set of numbers of the URLs that URL `i` links to.
- `visited` becomes a `boolean[]`, where `visited[i]` is `true` once URL `i` has been added to the queue.

Only URLs that are part of a link get a number. If `a` or `b` has no number, it is not part of any link, so we return `false` right away.

The BFS itself does not change. It just works with numbers instead of strings. On the biggest inputs, this version runs about 4 to 7 times faster.

```java
import java.util.ArrayList;
import java.util.HashMap;
import java.util.HashSet;
import java.util.LinkedList;
import java.util.List;
import java.util.Map;
import java.util.Queue;
import java.util.Set;

public class UrlLinkChecker {
    // Gives every URL that is part of a link its own number: 0, 1, 2, ...
    Map<String, Integer> ids = new HashMap<>();

    // links.get(i) holds the numbers of all URLs we can reach from URL i by following one link.
    // A set keeps a repeated log entry only once.
    List<Set<Integer>> links = new ArrayList<>();

    public UrlLinkChecker(List<String> logs) {
        for (String log : logs) {
            // Each entry looks like "url,referrer"
            String[] parts = log.split(",");
            String url = parts[0];
            String referrer = parts[1];

            // "-" means the page was opened directly, so there is no link
            if (referrer.equals("-")) {
                continue;
            }

            // The visitor went from referrer to url, so add the link referrer -> url
            int fromId = getId(referrer);
            int toId = getId(url);
            links.get(fromId).add(toId);
        }
    }

    // Returns the number of url. A URL seen for the first time gets the next free number.
    int getId(String url) {
        if (!ids.containsKey(url)) {
            ids.put(url, links.size());
            links.add(new HashSet<>());
        }
        return ids.get(url);
    }

    public boolean areURLsLinked(String a, String b) {
        // A URL without a number is not part of any link, so it cannot be linked
        if (!ids.containsKey(a) || !ids.containsKey(b)) {
            return false;
        }
        int startId = ids.get(a);
        int targetId = ids.get(b);

        // visited[i] becomes true once URL i is added to the queue.
        // This stops us from going around a cycle forever.
        boolean[] visited = new boolean[links.size()];
        Queue<Integer> queue = new LinkedList<>();
        visited[startId] = true;
        queue.add(startId);

        while (!queue.isEmpty()) {
            int currentId = queue.poll();
            for (int nextId : links.get(currentId)) {
                if (nextId == targetId) {
                    return true;
                }
                if (!visited[nextId]) {
                    visited[nextId] = true;
                    queue.add(nextId);
                }
            }
        }
        return false;
    }
}
```


## Complexity

Let `n` be the number of log entries and `q` the number of calls to `areURLsLinked`.

- **Constructor:** `O(n)`. Each entry is read once.
- **areURLsLinked:** `O(n)` per call. There are at most `2n` URLs and `n` links, and BFS looks at each of them at most once.
- **Total time:** `O(n + q * n)`, about `10^7` steps in the worst case. The basic solution needs about `10^11`.
- **Space:** `O(n)` for `ids` and `links`, plus `O(n)` for `visited` and the queue during a call.