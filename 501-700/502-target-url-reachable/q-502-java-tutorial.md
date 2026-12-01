# Check If Target URL Is Reachable by Following Links in Java

#### Problem Statement
[https://codezym.com/question/502-target-url-reachable](https://codezym.com/question/502-target-url-reachable)

Think of every page as a node of a graph and every link as a one-way arrow from `fromUrl` to `toUrl`. The question becomes: if we start at `startUrl` and only move along arrows, can we land on `targetUrl`?

The core idea: explore pages outward from `startUrl`, one step at a time, and remember every page we have already reached. If `targetUrl` shows up, the answer is `true`. If we run out of new pages first, the answer is `false`. This walk is called **BFS (breadth first search)**.

We will first write the walk in the simplest way, by scanning the whole list of links every time we need the links of one page. Then we will remove that slow scan with a map that groups the links by page, built once before the walk starts.

## Understanding the Links

Here are the links from Example 4:

```
blog.io --> blog.io/posts --> blog.io/post/7 --> news.io
   ^                                 |
   |                                 |
   +---------------------------------+
```

From `blog.io/posts` we can go to `blog.io/post/7`, and from there to `news.io`. So the answer is `true`.

Notice the cycle `blog.io --> blog.io/posts --> blog.io/post/7 --> blog.io`. A walk that does not remember where it has been can go around it forever. This is why we keep a **`visited` set** of pages we have already reached. A page that is already in the set is skipped.

## Solution 1: Scan All Links for Every Page

We keep a **queue** of pages that we have reached, but whose links we have not followed yet.

- If `startUrl` equals `targetUrl`, return `true` right away.
- Put `startUrl` in the queue and mark it as visited.
- Take a page out of the queue and scan all the links. Every link that starts at this page leads to a next page.
- If the next page is `targetUrl`, return `true`. If it is not visited yet, mark it as visited and add it to the queue.
- When the queue is empty, every page we can reach has been checked, so return `false`.

URLs never contain a comma, so splitting a link at `","` always gives exactly two parts: `fromUrl` and `toUrl`.

```java
if (startUrl.equals(targetUrl)) {
    return true;
}

Set<String> visited = new HashSet<>();
Queue<String> queue = new ArrayDeque<>();
visited.add(startUrl);
queue.add(startUrl);

while (!queue.isEmpty()) {
    String page = queue.poll();

    // scan every link to find the ones that start at this page
    for (String link : links) {
        String[] parts = link.split(",");
        String fromUrl = parts[0];
        String toUrl = parts[1];
        if (!fromUrl.equals(page)) {
            continue; // this link starts at some other page
        }

        if (toUrl.equals(targetUrl)) {
            return true;
        }
        if (!visited.contains(toUrl)) {
            visited.add(toUrl);
            queue.add(toUrl);
        }
    }
}
return false;
```

We mark a page as visited at the moment we add it to the queue. So no page is ever added to the queue twice.

**The problem:** every page we take out of the queue scans all `n` links. Say the links form one long chain of `100,000` pages and we have to walk all of it. That is `100,000` scans of `100,000` links each, about `10^10` steps, which is far too slow.

## Solution 2: Group the Links by Page in a Map

The slow part is finding the links that start at a page. These links never change during the walk, so we can find them all once, before the walk starts.

We go over the links one time and build a **map `outLinks`**: each page points to the list of pages it links to. For Example 4 it looks like this:

```
blog.io        -> [blog.io/posts]
blog.io/posts  -> [blog.io/post/7]
blog.io/post/7 -> [blog.io, news.io]
```

Now the links of a page are just one map lookup away. The rest of the walk stays exactly the same.

Two small details:

- A page with no links of its own, like a `startUrl` that is not in any link, has no entry in the map. `getOrDefault` gives an empty list for it, so there is nothing to follow.
- We use a queue and a loop instead of recursion. A chain of `100,000` links would make the recursion `100,000` calls deep, which can overflow Java's call stack.

### Java Code

```java
import java.util.*;

public class CheckIfTargetUrlIsReachableByFollowingLinks {
    public CheckIfTargetUrlIsReachableByFollowingLinks() {
    }

    public boolean isReachable(List<String> links, String startUrl, String targetUrl) {
        // no link needs to be followed
        if (startUrl.equals(targetUrl)) {
            return true;
        }

        // page -> pages it links to
        Map<String, List<String>> outLinks = new HashMap<>();
        for (String link : links) {
            String[] parts = link.split(",");
            String fromUrl = parts[0];
            String toUrl = parts[1];
            outLinks.putIfAbsent(fromUrl, new ArrayList<>());
            outLinks.get(fromUrl).add(toUrl);
        }

        // pages already reached, so cycles and repeated links can't trap us
        Set<String> visited = new HashSet<>();
        // pages reached, whose links we still have to follow
        Queue<String> queue = new ArrayDeque<>();
        visited.add(startUrl);
        queue.add(startUrl);

        while (!queue.isEmpty()) {
            String page = queue.poll();

            for (String nextPage : outLinks.getOrDefault(page, new ArrayList<>())) {
                if (nextPage.equals(targetUrl)) {
                    return true;
                }
                if (!visited.contains(nextPage)) {
                    visited.add(nextPage);
                    queue.add(nextPage);
                }
            }
        }

        // every reachable page was checked and none of them is the target
        return false;
    }
}
```

### Complexity

Let `n` be the number of links.

- **Time:** `O(n)`. Building the map looks at each link once. In the walk, each page leaves the queue at most once, so each link is followed at most once.
- **Space:** `O(n)` for the map, the set and the queue.

A URL is at most `100` characters long, so splitting or hashing one is a small fixed cost.