# Design System to Count Song Upvotes in Python

#### Problem Statement
[https://codezym.com/question/507-count-song-upvotes](https://codezym.com/question/507-count-song-upvotes)


Counting votes is easy. The real challenge is returning the top `k` songs of an artist fast, again and again.


The key idea: an upvote changes only one song, and its votes only go up. So instead of sorting all songs on every request, we keep a small top `k` list ready for each artist and fix it on every upvote. Returning the top songs then just means copying that list.


We will start with a simple brute force solution, see why it is slow, and then improve it using this idea. The final solution uses only a dictionary and a list.


## Solution 1: Brute Force (Sort on Every Request)

Keep a dictionary from each artist to its songs and their votes. An upvote just adds 1.


When `getTopKSongs` is called, sort all songs of that artist and return the first `k`.

```python
class SongVoteTracker:
    def __init__(self, k: int):
        self.k = k
        # artistName -> {songName -> votes}
        self.votesByArtist = {}

    def upvoteSongByOne(self, songName: str, artistName: str) -> None:
        votes = self.votesByArtist.setdefault(artistName, {})
        votes[songName] = votes.get(songName, 0) + 1

    def getTopKSongs(self, artistName: str) -> List[str]:
        votes = self.votesByArtist.get(artistName, {})
        # more votes first, if votes are equal then smaller name first
        songs = sorted(votes, key=lambda song: (-votes[song], song))
        return songs[:self.k]
```

### What is wrong with it?

Every request sorts **all** songs of the artist, even though we need only `k` of them.


One artist can have up to 90,000 songs, and there can be 10,000 requests. Sorting 90,000 songs 10,000 times is far too slow.


## Solution 2: Keep a Top K List Ready for Each Artist

### The key observation

An upvote changes the votes of just one song, and the votes only go up. All other songs stay exactly the same.


So the top `k` list of that artist can change in only two ways:

1. The song is already in the list. It may move up a few places.
2. The song is not in the list. It may enter the list and push out the last song.


Nothing else can happen. So instead of sorting again and again, we fix the list right away on every upvote. Then `getTopKSongs` only has to return a copy of it.


### Data structures

**`votesByArtist`**: a dictionary from artist to another dictionary of song name to votes.


It stores the votes of **every** song, even songs that are not in the top list. A song that gets pushed out can come back later, so we must not lose its votes. Keeping songs per artist also keeps `rain` by `nora` and `rain` by `leo` apart.


**`topSongsByArtist`**: a dictionary from artist to a list of at most `k` song names, best song first.


This is the answer, always kept ready. A plain list is enough because it never holds more than `k ≤ 100` songs, so scanning it is cheap.


### How `upvoteSongByOne` works

1. Add one vote to the song in `votesByArtist`.
2. Look for the song in the artist's top list.
   - **Found:** go to step 3.
   - **Not found, and the list has fewer than `k` songs:** add the song at the bottom. A list this short already holds every song of the artist, so a new song always gets a place.
   - **Not found, and the song now beats the last song in the list:** put it in place of the last song.
   - **Otherwise:** stop. The list stays the same.
3. Move the song up. While it beats the song just above it, swap the two.


The song only gained a vote, so it never has to move down.


Song A **beats** song B if A has more votes, or the same votes and a smaller name. This rule lives in one small helper method, `isBetter()`, so it is written only once.


### How `getTopKSongs` works

Return a copy of the artist's top list, or an empty list if the artist has no votes yet.


We return a copy so that the caller cannot change our stored list by mistake.


### Dry run (Example 1, k = 2)

| Call | Votes after the call | Top list after the call |
|---|---|---|
| upvote sunrise | sunrise: 1 | [sunrise] |
| upvote ocean | sunrise: 1, ocean: 1 | [ocean, sunrise] |
| upvote sunrise | sunrise: 2, ocean: 1 | [sunrise, ocean] |
| upvote lanterns | sunrise: 2, ocean: 1, lanterns: 1 | [sunrise, lanterns] |
| upvote ocean | sunrise: 2, ocean: 2, lanterns: 1 | [ocean, sunrise] |


In row 4, `lanterns` ties with the last song `ocean` but has a smaller name, so it pushes `ocean` out.


In row 5, `ocean` gets its second vote, beats `lanterns`, and then moves above `sunrise` because of its smaller name. This works only because the votes of `ocean` were still saved in `votesByArtist` while it was out of the list.


### Complexity

- `upvoteSongByOne`: O(k). Looking for the song (`in` and `index()`) and moving it up each scan at most `k` songs.
- `getTopKSongs`: O(k) to copy the list.
- Space: O(number of songs) for the votes. Each top list holds at most `k` names.


With `k ≤ 100`, every call takes at most a few hundred simple steps.


### Why not keep all songs in a sorted set?

Python has no built-in sorted set, so you would need an extra library like `sortedcontainers`. On every vote you would also have to take the song out, change its votes and put it back in. And it keeps every song sorted, while we only ever need `k` of them.


The top list needs only a dictionary and a list. Its one limit is that it depends on votes never going down. If songs could lose votes, a song outside the list might need to come back in, and then a sorted collection of all songs would be the better choice.


### Python Code

```python
from typing import Dict, List


class SongVoteTracker:
    def __init__(self, k: int):
        self.k = k
        # artistName -> {songName -> votes}. Holds every upvoted song of the artist.
        self.votesByArtist = {}
        # artistName -> names of its top k songs, best song first.
        self.topSongsByArtist = {}

    def upvoteSongByOne(self, songName: str, artistName: str) -> None:
        if artistName not in self.votesByArtist:
            self.votesByArtist[artistName] = {}
            self.topSongsByArtist[artistName] = []
        votes = self.votesByArtist[artistName]
        topSongs = self.topSongsByArtist[artistName]

        votes[songName] = votes.get(songName, 0) + 1

        index = topSongs.index(songName) if songName in topSongs else -1
        if index == -1:
            if len(topSongs) < self.k:
                # There is still room, so the song joins at the bottom.
                topSongs.append(songName)
            elif self.isBetter(songName, topSongs[self.k - 1], votes):
                # The song now beats the last one, so it takes its place.
                topSongs[self.k - 1] = songName
            else:
                # Not good enough for the top list yet.
                return
            index = len(topSongs) - 1

        # The song only gained a vote, so it can only move up.
        while index > 0 and self.isBetter(songName, topSongs[index - 1], votes):
            topSongs[index], topSongs[index - 1] = topSongs[index - 1], topSongs[index]
            index -= 1

    def getTopKSongs(self, artistName: str) -> List[str]:
        # Return a copy, so the caller cannot change our stored list.
        return list(self.topSongsByArtist.get(artistName, []))

    def isBetter(self, songA: str, songB: str, votes: Dict[str, int]) -> bool:
        """Returns True if songA should be ranked above songB."""
        if votes[songA] != votes[songB]:
            return votes[songA] > votes[songB]
        return songA < songB
```