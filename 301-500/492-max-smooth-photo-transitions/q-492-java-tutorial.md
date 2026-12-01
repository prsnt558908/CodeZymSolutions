# Maximum Smooth Transitions in a Photo Slideshow in Java

#### Problem Statement
[https://codezym.com/question/492-max-smooth-photo-transitions](https://codezym.com/question/492-max-smooth-photo-transitions)


## Core Idea

Think of building the slideshow from left to right. Each photo we keep is added to the end.

If the new photo has the same orientation as the last kept photo, we get one more smooth transition. If not, we get nothing, and the slideshow now ends with the other orientation.

So to know what a new photo is worth, we only need one thing: does the slideshow end with `P` or with `L` right now?

Keeping just one orientation is not enough. In Example 3, keeping only the landscape photos gives 3 and keeping only the portrait photos gives 4, but the best answer is 6.

We start with a brute force that tries every keep or remove choice. Then we use the idea above to walk through the photos once, remembering just two numbers: the most smooth transitions of a slideshow that ends with `P`, and of one that ends with `L`.


## Simple Solution: Try Every Keep or Remove Choice (Recursion)

Every photo has two choices: remove it or keep it. We try both with recursion and return the better one.

We also pass `last`, the orientation of the last kept photo. It tells us if keeping the current photo gives a smooth transition.

```java
public int maxSmoothTransitions(String photos) {
    return bestFrom(photos, 0, ' ');
}

// Most smooth transitions we can still get from photos[index] onwards.
// last = orientation of the last kept photo, or ' ' if no photo is kept yet.
int bestFrom(String photos, int index, char last) {
    if (index == photos.length()) {
        return 0;
    }
    char photo = photos.charAt(index);

    // choice 1: remove this photo, the last kept photo stays the same
    int remove = bestFrom(photos, index + 1, last);

    // choice 2: keep this photo, it is smooth only if it matches the last kept photo
    int keep = (photo == last ? 1 : 0) + bestFrom(photos, index + 1, photo);

    return Math.max(remove, keep);
}
```


### Problems with this approach

Each photo doubles the number of choices. With `n` photos there are `2^n` ways to keep or remove them, and the recursion tries all of them. For 200,000 photos it would never finish.

Time complexity: `O(2^n)`.

But notice that `bestFrom` only needs `index` and `last`, and `last` has just 3 possible values. For the future, the only thing that matters about the photos kept so far is how the slideshow ends. The next solution is built on exactly this.


## Better Solution: Remember the Best Slideshow for Each Ending

Take two slideshows made from the photos seen so far, where both end with a portrait photo. Every future photo treats them the same way. A portrait photo adds 1 to both. A landscape photo adds 0 to both.

So the one with more smooth transitions right now can never fall behind the other. We can forget the weaker one.

This means that while walking through the photos, we only need two numbers:

- `endsWithP`: the most smooth transitions of a slideshow, made from the photos seen so far, whose last photo is portrait.
- `endsWithL`: the same, but the last photo is landscape.

Two plain `int` variables are enough. We do not need an array for every position, because each step only uses the values from the step before.

When the next photo is portrait, there are two ways to end a slideshow with it:

1. Add it after the best slideshow that ends with `P`. That is one more smooth transition: `endsWithP + 1`.
2. Add it after the best slideshow that ends with `L`. The screen rotates, so there is no gain: `endsWithL`.

So we set `endsWithP = max(endsWithP + 1, endsWithL)`. A landscape photo works the same way, with `P` and `L` swapped.

What about removing the photo? For `endsWithL` nothing changes, which is the same as removing it. For `endsWithP`, keeping the photo always gives at least 1 more than removing it, so removing never helps there.

**Why start at -1?** At the start no slideshow exists, so we use `-1` to mean "none yet". If we started at 0, the first photo would wrongly earn a smooth transition. With `-1`, the first portrait photo gets `endsWithP + 1 = -1 + 1 = 0`, which is right, because a slideshow with one photo has 0 transitions.

At the end, the best slideshow can end with either orientation, so the answer is `max(endsWithP, endsWithL)`.


### Dry Run

Here is Example 3, `photos = "LLLPLPPPP"`. The value that changes at each step is in bold, and the last column shows one slideshow that gives it.

| Photo | `endsWithP` | `endsWithL` | Slideshow for the new value |
|---|---|---|---|
| start | -1 | -1 | none yet |
| L | -1 | **0** | L |
| L | -1 | **1** | LL |
| L | -1 | **2** | LLL |
| P | **2** | 2 | LLLP |
| L | 2 | **3** | LLLL |
| P | **3** | 3 | LLLLP |
| P | **4** | 3 | LLLLPP |
| P | **5** | 3 | LLLLPPP |
| P | **6** | 3 | LLLLPPPP |

Look at the fifth photo, `L`. The best choice is `endsWithL + 1 = 3`, which builds on `LLL` and skips the portrait photo before it. We never wrote any code to remove a photo. It happens on its own when the formula picks the better slideshow.

The answer is `max(6, 3) = 6`.


### Complexity

- **Time:** `O(n)`, one pass over the photos.
- **Space:** `O(1)`, just two numbers.


### Java Code

```java
public class MaximumSmoothTransitions {
    public MaximumSmoothTransitions() {
    }

    public int maxSmoothTransitions(String photos) {
        // best smooth transitions of a slideshow that ends with a portrait photo
        // -1 means no such slideshow exists yet
        int endsWithP = -1;
        // best smooth transitions of a slideshow that ends with a landscape photo
        int endsWithL = -1;

        for (int i = 0; i < photos.length(); i++) {
            if (photos.charAt(i) == 'P') {
                // after a 'P' slideshow: +1 smooth transition
                // after an 'L' slideshow: the screen rotates, +0
                endsWithP = Math.max(endsWithP + 1, endsWithL);
            } else {
                // after an 'L' slideshow: +1 smooth transition
                // after a 'P' slideshow: the screen rotates, +0
                endsWithL = Math.max(endsWithL + 1, endsWithP);
            }
        }

        // the best slideshow can end with either orientation
        return Math.max(endsWithP, endsWithL);
    }
}
```