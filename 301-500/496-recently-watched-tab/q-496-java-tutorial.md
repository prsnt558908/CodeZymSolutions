# Design Most Recently Watched Tab for Video Service in Java

#### Problem Statement
[https://codezym.com/question/496-recently-watched-tab](https://codezym.com/question/496-recently-watched-tab)


## Core Idea

Each user's tab is an ordered list of videos with no repeats, newest first. To keep the calls fast, three small jobs must be quick: find a video, take it out from wherever it is, and put it at the front.

A **hash map** is great at finding things. A **doubly linked list** is great at taking an item out and putting it at the front. Used together, they make `watchVideo` and `removeVideo` run in `O(1)`. This is the same pair of data structures used in an LRU cache.

Each user gets their own small `UserTab` object that holds one list and one map. The main class only keeps a map from `userId` to that user's tab.


## Simple Solution: One List per User

The first idea is to keep a normal list for each user, with the most recent video at index 0.

```java
// userId -> that user's videos, most recent first
Map<String, List<String>> tabs = new HashMap<>();

public void watchVideo(String userId, String videoId) {
    List<String> videos = tabs.get(userId);
    if (videos == null) {
        videos = new ArrayList<>();
        tabs.put(userId, videos);
    }
    videos.remove(videoId);   // scans the list to find the old entry
    videos.add(0, videoId);   // shifts every other video one place right
}

public boolean removeVideo(String userId, String videoId) {
    List<String> videos = tabs.get(userId);
    return videos != null && videos.remove(videoId);
}
```

`getRecentlyWatched` just returns the first `limit` videos of the list.

This gives the right answers, but it is slow.

`videos.remove(videoId)` checks the videos one by one until it finds a match. `videos.add(0, videoId)` moves every other video one place to the right to make room at the front.

So a single call can take time proportional to the size of the tab. If one user watches 100,000 different videos, the i-th watch looks at about i videos. That adds up to about 5 billion steps, which is far too slow.


## Better Solution: Hash Map + Doubly Linked List

The simple solution is slow for two reasons. We fix each one with a better data structure.


### Fix 1: Find a video without scanning

Keep a map from `videoId` to that video's entry in the list. Now finding a video takes `O(1)`.

But the map cannot store an index. Every time a video is added at the front, the index of every other video changes. So the map must point to something that does not change when other videos come and go. That is the second fix.


### Fix 2: Move a video without shifting the others

Use a **doubly linked list**. Each video is a `VideoNode` that knows the node before it (`prev`) and the node after it (`next`).

- To take a node out, we join its two neighbours to each other.
- To put a node at the front, we link it in right after the start of the list.

Both need only a few link changes, however long the tab is. A node stays the same object wherever it sits in the list, so the map can safely point to it.

Why doubly linked? To take a node out, we must change the `next` of the node before it. With only `next` links, finding that node would need a scan from the start.


### Dummy head and tail

Each tab starts with two dummy nodes, `head` and `tail`. They hold no video. They only mark the two ends of the list.

Because of them, every real node always has a node before it and a node after it. So adding and removing never need special cases for an empty tab, or for the first or last video.


### Walkthrough

Here is alice's list in Example 1:

```
watchVideo("alice", "movie7")   head <-> movie7 <-> tail
watchVideo("alice", "show2")    head <-> show2 <-> movie7 <-> tail
watchVideo("alice", "doc5")     head <-> doc5 <-> show2 <-> movie7 <-> tail
watchVideo("alice", "movie7")   head <-> movie7 <-> doc5 <-> show2 <-> tail
```

On the last call, the map gives us the `movie7` node directly. We unlink it from the end and add it after `head`. `doc5` and `show2` are never touched.

`getRecentlyWatched("alice", 2)` starts at `head.next` and walks forward. It stops after 2 videos and returns `["movie7", "doc5"]`.


### Remove and watch again

`removeVideo` deletes the video from the map and unlinks its node. Its two neighbours get joined, so all other videos keep their order.

A removed video is no longer in the map. If the user watches it again, it is treated as a new video and goes in at the front.

A user who has never watched anything has no tab yet. For them, `getRecentlyWatched` returns an empty list and `removeVideo` returns `false`.


### Why these classes

- **`VideoNode`**: one entry in a tab. The map points to these nodes, so we can jump straight to any video.
- **`UserTab`**: one user's list and map, kept together. All the linking code lives here, so it is written once and the main class stays small.
- **`RecentlyWatchedTab`**: maps each `userId` to its `UserTab` and sends every call to the right tab.


### Code

```java
import java.util.*;

/**
 * One video in a user's tab.
 * prev and next link it to the videos before and after it.
 */
class VideoNode {
    String videoId;
    VideoNode prev;
    VideoNode next;

    VideoNode(String videoId) {
        this.videoId = videoId;
    }
}

/**
 * The tab of one user.
 * A doubly linked list keeps the videos in order, most recent first.
 * A map finds the node of any video in O(1).
 */
class UserTab {
    // Dummy nodes at both ends. They hold no video, they only mark the ends,
    // so adding or removing a node never needs a null check.
    VideoNode head = new VideoNode("");
    VideoNode tail = new VideoNode("");

    // videoId -> its node in the list
    Map<String, VideoNode> nodes = new HashMap<>();

    UserTab() {
        head.next = tail;
        tail.prev = head;
    }

    void watch(String videoId) {
        VideoNode node = nodes.get(videoId);
        if (node == null) {
            node = new VideoNode(videoId);
            nodes.put(videoId, node);
        } else {
            unlink(node); // take it out of its old position
        }
        addToFront(node);
    }

    List<String> getRecent(int limit) {
        List<String> result = new ArrayList<>();
        VideoNode current = head.next;
        while (current != tail && result.size() < limit) {
            result.add(current.videoId);
            current = current.next;
        }
        return result;
    }

    boolean remove(String videoId) {
        VideoNode node = nodes.remove(videoId);
        if (node == null) {
            return false;
        }
        unlink(node);
        return true;
    }

    // Puts the node right after head, so it becomes the most recent video.
    void addToFront(VideoNode node) {
        node.prev = head;
        node.next = head.next;
        head.next.prev = node;
        head.next = node;
    }

    // Joins the node's two neighbours to each other, which takes the node out.
    void unlink(VideoNode node) {
        node.prev.next = node.next;
        node.next.prev = node.prev;
    }
}

public class RecentlyWatchedTab {
    // userId -> that user's tab
    Map<String, UserTab> tabs;

    public RecentlyWatchedTab() {
        tabs = new HashMap<>();
    }

    public void watchVideo(String userId, String videoId) {
        UserTab tab = tabs.get(userId);
        if (tab == null) {
            tab = new UserTab();
            tabs.put(userId, tab);
        }
        tab.watch(videoId);
    }

    public List<String> getRecentlyWatched(String userId, int limit) {
        UserTab tab = tabs.get(userId);
        if (tab == null) {
            return new ArrayList<>(); // this user has not watched anything
        }
        return tab.getRecent(limit);
    }

    public boolean removeVideo(String userId, String videoId) {
        UserTab tab = tabs.get(userId);
        if (tab == null) {
            return false;
        }
        return tab.remove(videoId);
    }
}
```


## Complexity

- **Time:** `watchVideo` and `removeVideo` take `O(1)`. Each is one map lookup plus a few link changes. `getRecentlyWatched` takes `O(limit)`, because it walks at most `limit` nodes.
- **Space:** `O(U + V)`, where `U` is the number of users and `V` is the total number of videos across all tabs.