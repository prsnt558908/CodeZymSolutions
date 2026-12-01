# Check Whether URLs Are Linked Through Referrer Logs in Python

#### Problem Statement
[https://codezym.com/question/495-linked-urls-referrer-logs](https://codezym.com/question/495-linked-urls-referrer-logs)

Think of every URL as a point, and every log entry with a referrer as a one-way arrow from `referrer` to `url`. All these arrows together form a **directed graph**, which is simply a graph where every link has a direction.

The question "is `a` linked to `b`?" then becomes: if we start at `a` and keep following arrows, do we ever reach `b`?

So the solution has two parts. In the constructor, we read the logs once and store, for every URL, the URLs it links to.

In `areURLsLinked`, we run a **breadth-first search (BFS)** from `a`. BFS checks the URLs one link away first, then two links away, and so on. We stop as soon as we reach `b`, and we remember the URLs we have already seen, so cycles and self links can never trap us in a loop.


## Basic Solution: Scan All the Logs Again and Again

The most direct idea is to keep every link in one list, in the same order as the logs.

To answer a query, we keep a set `reached` that starts with just `a`. Then we scan the whole list. Whenever a link starts at a reached URL, the URL it leads to is reached too. We keep scanning until a full pass adds nothing new.

```python
def __init__(self, logs: List[str]):
    # Every link as (referrer, url), in the same order as the logs
    self.allLinks = []
    for log in logs:
        url, referrer = log.split(",")
        if referrer != "-":
            self.allLinks.append((referrer, url))

def areURLsLinked(self, a: str, b: str) -> bool:
    reached = {a}

    changed = True
    while changed:
        changed = False
        for referrer, url in self.allLinks:
            if referrer in reached and url not in reached:
                reached.add(url)
                changed = True
    return b in reached
```

This gives the right answer, but it is slow. We have no quick way to ask "which links start at this URL?", so every pass checks all the links, even the ones that have nothing to do with the URLs we just reached.

Take a long chain `/p0 → /p1 → ... → /p10000`, where the logs list the links from the end of the chain back to the start. Now each pass finds just one new URL. That is about `10,000` passes over `10,000` links, or `10^8` checks for a single query. With up to `1,000` queries, this is far too slow.


## Better Solution: Store the Links in a Dictionary and Use BFS

The fix is to group the links by the URL they start from. We build this dictionary once, in the constructor:

```python
self.links: Dict[str, Set[str]] = {}
```

The key is a URL. The value is the set of URLs we can reach from it by following one link. Now, from any URL, we can jump straight to the URLs it links to, without scanning the logs.

Why a `set` and not a `list`? The logs can repeat an entry, like `"/menu,/home"` in Example 1. A set keeps each link only once.

Then `areURLsLinked(a, b)` is a normal BFS:

1. Put `a` in a queue and mark it as visited.
2. Take the next URL out of the queue and look at every URL it links to.
3. If one of them is `b`, return `True`.
4. Otherwise, add each one that is not visited yet to the queue, and mark it as visited.
5. If the queue becomes empty, `b` cannot be reached, so return `False`.

The `visited` set is what protects us from cycles. In Example 1, `/home → /menu → /order → /home` is a cycle. Without `visited`, BFS would go around it forever. A self link like `/blog → /blog` is just a cycle of length one, so it is handled the same way.

We use a queue instead of recursion on purpose. A chain of `10,000` links would need recursion `10,000` calls deep, but Python stops at about `1,000` nested calls by default.

For the queue we use `deque` from `collections`. Taking the first item out of a normal list is slow, because every other item has to move one place forward. A `deque` does it in a single step.

A URL that never appears in the logs has no entry in the dictionary, so its BFS ends right away and we return `False`.

```python
def __init__(self, logs: List[str]):
    self.links: Dict[str, Set[str]] = {}
    for log in logs:
        url, referrer = log.split(",")

        # "-" means the page was opened directly, so there is no link
        if referrer == "-":
            continue
        if referrer not in self.links:
            self.links[referrer] = set()
        self.links[referrer].add(url)

def areURLsLinked(self, a: str, b: str) -> bool:
    visited = {a}
    queue = deque([a])

    while queue:
        current = queue.popleft()
        # A URL with no outgoing links gives an empty set
        for nextUrl in self.links.get(current, set()):
            if nextUrl == b:
                return True
            if nextUrl not in visited:
                visited.add(nextUrl)
                queue.append(nextUrl)
    return False
```

### Dry Run

Example 1, `areURLsLinked("/order", "/menu")`:

- Queue: `[/order]`. Visited: `{/order}`.
- Take `/order`. It links to `/home`, which is not `/menu`, so add it. Queue: `[/home]`.
- Take `/home`. It links to `/menu`, which is `b`. Return `True`.

Example 1, `areURLsLinked("/menu", "/faq")`:

- BFS visits `/menu`, then `/order`, then `/home`.
- `/home` links back to `/menu`, which is already visited, so it is not added again.
- The queue is now empty and we never saw `/faq`. Return `False`.


## Final Solution: Give Every URL a Number

The BFS above is already fast enough on paper. But in the worst case, each of the `1,000` queries walks through all `10,000` links, so the `visited` set is checked and updated about `10^7` times. Making each of those steps cheaper really pays off.

A set of strings does several steps for each check: it works out where the string should be stored, compares strings, and sometimes has to grow. Reading one item of a list by its index is a single step.

So we give every URL a number the first time we see it: `0`, `1`, `2` and so on.

- `ids` maps a URL to its number.
- `links` is a list where `links[i]` is the set of numbers of the URLs that URL `i` links to.
- `visited` becomes a list of `True` or `False` values, where `visited[i]` is `True` once URL `i` has been added to the queue.

Only URLs that are part of a link get a number. If `a` or `b` has no number, it is not part of any link, so we return `False` right away.

The BFS itself does not change. It just works with numbers instead of strings. On the biggest inputs, this version runs about 4 to 7 times faster.

```python
from collections import deque
from typing import Dict, List, Set


class UrlLinkChecker:
    def __init__(self, logs: List[str]):
        # Gives every URL that is part of a link its own number: 0, 1, 2, ...
        self.ids: Dict[str, int] = {}

        # links[i] holds the numbers of all URLs we can reach from URL i by following one link.
        # A set keeps a repeated log entry only once.
        self.links: List[Set[int]] = []

        for log in logs:
            # Each entry looks like "url,referrer"
            url, referrer = log.split(",")

            # "-" means the page was opened directly, so there is no link
            if referrer == "-":
                continue

            # The visitor went from referrer to url, so add the link referrer -> url
            fromId = self.getId(referrer)
            toId = self.getId(url)
            self.links[fromId].add(toId)

    def getId(self, url: str) -> int:
        """Returns the number of url. A URL seen for the first time gets the next free number."""
        if url not in self.ids:
            self.ids[url] = len(self.links)
            self.links.append(set())
        return self.ids[url]

    def areURLsLinked(self, a: str, b: str) -> bool:
        # A URL without a number is not part of any link, so it cannot be linked
        if a not in self.ids or b not in self.ids:
            return False
        startId = self.ids[a]
        targetId = self.ids[b]

        # visited[i] becomes True once URL i is added to the queue.
        # This stops us from going around a cycle forever.
        visited = [False] * len(self.links)
        queue = deque([startId])
        visited[startId] = True

        while queue:
            currentId = queue.popleft()
            for nextId in self.links[currentId]:
                if nextId == targetId:
                    return True
                if not visited[nextId]:
                    visited[nextId] = True
                    queue.append(nextId)
        return False
```


## Complexity

Let `n` be the number of log entries and `q` the number of calls to `areURLsLinked`.

- **Constructor:** `O(n)`. Each entry is read once.
- **areURLsLinked:** `O(n)` per call. There are at most `2n` URLs and `n` links, and BFS looks at each of them at most once.
- **Total time:** `O(n + q * n)`, about `10^7` steps in the worst case. The basic solution needs about `10^11`.
- **Space:** `O(n)` for `ids` and `links`, plus `O(n)` for `visited` and the queue during a call.