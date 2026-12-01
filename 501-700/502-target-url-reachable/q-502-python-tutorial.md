# Check If Target URL Is Reachable by Following Links in Python

#### Problem Statement
[https://codezym.com/question/502-target-url-reachable](https://codezym.com/question/502-target-url-reachable)

Think of every page as a node of a graph and every link as a one-way arrow from `fromUrl` to `toUrl`. The question becomes: if we start at `startUrl` and only move along arrows, can we land on `targetUrl`?

The core idea: explore pages outward from `startUrl`, one step at a time, and remember every page we have already reached. If `targetUrl` shows up, the answer is `True`. If we run out of new pages first, the answer is `False`. This walk is called **BFS (breadth first search)**.

We will first write the walk in the simplest way, by scanning the whole list of links every time we need the links of one page. Then we will remove that slow scan with a dictionary that groups the links by page, built once before the walk starts.

## Understanding the Links

Here are the links from Example 4:

```
blog.io --> blog.io/posts --> blog.io/post/7 --> news.io
   ^                                 |
   |                                 |
   +---------------------------------+
```

From `blog.io/posts` we can go to `blog.io/post/7`, and from there to `news.io`. So the answer is `True`.

Notice the cycle `blog.io --> blog.io/posts --> blog.io/post/7 --> blog.io`. A walk that does not remember where it has been can go around it forever. This is why we keep a **`visited` set** of pages we have already reached. A page that is already in the set is skipped.

## Solution 1: Scan All Links for Every Page

We keep a **queue** of pages that we have reached, but whose links we have not followed yet. We use `collections.deque` for it, because `popleft()` takes a page from the front in `O(1)`. A plain list would need `pop(0)`, which has to shift every other item, so it gets slow on big lists.

- If `startUrl` equals `targetUrl`, return `True` right away.
- Put `startUrl` in the queue and mark it as visited.
- Take a page out of the queue and scan all the links. Every link that starts at this page leads to a next page.
- If the next page is `targetUrl`, return `True`. If it is not visited yet, mark it as visited and add it to the queue.
- When the queue is empty, every page we can reach has been checked, so return `False`.

URLs never contain a comma, so `link.split(",")` always gives exactly two parts: `fromUrl` and `toUrl`.

```python
if startUrl == targetUrl:
    return True

visited = {startUrl}
queue = deque([startUrl])

while queue:
    page = queue.popleft()

    # scan every link to find the ones that start at this page
    for link in links:
        fromUrl, toUrl = link.split(",")
        if fromUrl != page:
            continue  # this link starts at some other page

        if toUrl == targetUrl:
            return True
        if toUrl not in visited:
            visited.add(toUrl)
            queue.append(toUrl)

return False
```

We mark a page as visited at the moment we add it to the queue. So no page is ever added to the queue twice.

**The problem:** every page we take out of the queue scans all `n` links. Say the links form one long chain of `100,000` pages and we have to walk all of it. That is `100,000` scans of `100,000` links each, about `10^10` steps, which is far too slow.

## Solution 2: Group the Links by Page in a Dictionary

The slow part is finding the links that start at a page. These links never change during the walk, so we can find them all once, before the walk starts.

We go over the links one time and build a **dictionary `outLinks`**: each page points to the list of pages it links to. For Example 4 it looks like this:

```
blog.io        -> [blog.io/posts]
blog.io/posts  -> [blog.io/post/7]
blog.io/post/7 -> [blog.io, news.io]
```

Now the links of a page are just one dictionary lookup away. The rest of the walk stays exactly the same.

Two small details:

- A page with no links of its own, like a `startUrl` that is not in any link, has no entry in the dictionary. `outLinks.get(page, [])` gives an empty list for it, so there is nothing to follow.
- We use a queue and a loop instead of recursion. A chain of `100,000` links would make the recursion `100,000` calls deep. Python stops at about `1,000` nested calls by default, so it would crash with a `RecursionError`.

### Python Code

```python
from collections import deque
from typing import List


class CheckIfTargetUrlIsReachableByFollowingLinks:
    def __init__(self):
        pass

    def isReachable(self, links: List[str], startUrl: str, targetUrl: str) -> bool:
        # no link needs to be followed
        if startUrl == targetUrl:
            return True

        # page -> pages it links to
        outLinks = {}
        for link in links:
            fromUrl, toUrl = link.split(",")
            if fromUrl not in outLinks:
                outLinks[fromUrl] = []
            outLinks[fromUrl].append(toUrl)

        # pages already reached, so cycles and repeated links can't trap us
        visited = {startUrl}
        # pages reached, whose links we still have to follow
        queue = deque([startUrl])

        while queue:
            page = queue.popleft()

            for nextPage in outLinks.get(page, []):
                if nextPage == targetUrl:
                    return True
                if nextPage not in visited:
                    visited.add(nextPage)
                    queue.append(nextPage)

        # every reachable page was checked and none of them is the target
        return False
```

### Complexity

Let `n` be the number of links.

- **Time:** `O(n)`. Building the dictionary looks at each link once. In the walk, each page leaves the queue at most once, so each link is followed at most once.
- **Space:** `O(n)` for the dictionary, the set and the queue.

A URL is at most `100` characters long, so splitting or hashing one is a small fixed cost.