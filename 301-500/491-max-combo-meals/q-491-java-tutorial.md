# Maximum Number of Combo Meals From Menu Sections in Java

#### Problem Statement
[https://codezym.com/question/491-max-combo-meals](https://codezym.com/question/491-max-combo-meals)


## Core Idea

We need to split `totalDishes` into at least two sections so that the product of the section sizes is as large as possible.

Not every split is equal. With 6 dishes, sections of 1 and 5 give 5 combos, 2 and 4 give 8, but 3 and 3 give 9.

We start with a brute force that tries every split. Then we make it fast by remembering answers for smaller menus (dynamic programming). Finally we use a simple math rule that needs no array at all: make as many sections of 3 as possible.


## Simple Solution: Try Every Split (Recursion)

Pick the size of the first section, from 1 up to `totalDishes - 1`. The remaining dishes then have two choices:

1. Stay together as one section.
2. Be split again into more sections. This is the same problem on a smaller menu, so we use recursion.

We take whichever choice gives more combos, multiply it by the first section size and keep the best result.

```java
// Most combo meals when totalDishes must be split into at least two sections
int maxComboMeals(int totalDishes) {
    int best = 0;
    // the first section gets "first" dishes, the rest get the remaining dishes
    for (int first = 1; first < totalDishes; first++) {
        int rest = totalDishes - first;
        // the rest can stay as one section, or be split again
        int restBest = Math.max(rest, maxComboMeals(rest));
        best = Math.max(best, first * restBest);
    }
    return best;
}
```

Why `Math.max(rest, ...)`? Because `maxComboMeals(rest)` always splits the rest into at least two sections, and sometimes keeping it whole is better. For example, a rest of 3 dishes is worth 3 as one section, but only 1 × 2 = 2 when split.


### Problems with this approach

The same smaller menus are solved again and again. `maxComboMeals(10)` calls `maxComboMeals(9)` and `maxComboMeals(8)`, but `maxComboMeals(9)` also calls `maxComboMeals(8)`, and so on.

Every extra dish doubles the work. With `n` dishes the function runs `2^(n-1)` times. For 58 dishes that is about `1.4 × 10^17` calls, which is far too slow.

Time complexity: `O(2^n)`.


## Better Solution: Remember Answers for Smaller Menus

The brute force solves the same small menus many times. Instead, we solve each menu size once, store the answer and reuse it. This idea is called dynamic programming.

We keep an array `best`, where `best[i]` is the most combo meals for `i` dishes split into at least two sections. A simple array is enough because menu sizes are just the numbers 1 to `totalDishes`, so every answer gets its own index.

We fill it from small to large. To fill `best[dishes]`, we try every first section size, just like the brute force. But in place of the recursive call we read `best[rest]`, which is already filled because `rest` is smaller than `dishes`.

Here are the first few values:

| Dishes | Best menu | `best[dishes]` |
|---|---|---|
| 2 | 1 + 1 | 1 |
| 3 | 2 + 1 | 2 |
| 4 | 2 + 2 | 4 |
| 5 | 3 + 2 | 6 |
| 6 | 3 + 3 | 9 |
| 7 | 3 + 2 + 2 | 12 |
| 8 | 3 + 3 + 2 | 18 |

An `int` is safe here. The biggest answer, for 58 dishes, is 1,549,681,956. Every product we compute is the combo count of some real menu, so none of them can be bigger than that.


### Complexity

- **Time:** `O(n²)` because of the two nested loops. For 58 dishes that is under 2,000 steps.
- **Space:** `O(n)` for the `best` array.


### Java Code

```java
public class MaximumNumberOfComboMealsFromMenuSections {
    public MaximumNumberOfComboMealsFromMenuSections() {
    }

    public int maxComboMeals(int totalDishes) {
        // best[i] = most combo meals when i dishes are split into at least two sections.
        // best[1] stays 0 because a single dish cannot be split.
        int[] best = new int[totalDishes + 1];

        for (int dishes = 2; dishes <= totalDishes; dishes++) {
            // the first section gets "first" dishes
            for (int first = 1; first < dishes; first++) {
                int rest = dishes - first;
                // keep the rest as one section, or split it again (already solved in best[rest])
                int restBest = Math.max(rest, best[rest]);
                best[dishes] = Math.max(best[dishes], first * restBest);
            }
        }
        return best[totalDishes];
    }
}
```


## Best Solution: Make as Many Sections of 3 as Possible

Look at the table again. From 4 dishes onwards, each best menu in it is made only of sections of 2 and 3, with at most two sections of 2. This is not luck:

1. **A section of 1 is wasted.** Multiplying by 1 changes nothing. Moving that dish into another section makes that section bigger, so the product grows.
2. **A section bigger than 4 should be split.** A section of `s` dishes can become sections of 2 and `s - 2`. That gives `2 × (s - 2)` combos, which is more than `s` whenever `s` is more than 4. For example, 5 becomes 2 + 3 and gives 6 instead of 5.
3. **A section of 4 is the same as two sections of 2**, because 2 × 2 = 4.
4. **Two 3s beat three 2s.** Both use 6 dishes, but 3 × 3 = 9 while 2 × 2 × 2 = 8. So we use 3s whenever we can.

So we keep making sections of 3 while more than 4 dishes are left. Then 2, 3 or 4 dishes remain:

- **2 left:** one section of 2.
- **3 left:** one section of 3.
- **4 left:** two sections of 2, giving 2 × 2 = 4. Taking another 3 here would leave a section of 1, and 3 × 1 = 3 is worse.

In every case the leftover multiplies the answer by exactly the number of dishes left. So the code simply multiplies by `dishesLeft` at the end.

For example, with 14 dishes we make four sections of 3 (14 → 11 → 8 → 5 → 2). Then 2 dishes are left, so the answer is 3 × 3 × 3 × 3 × 2 = 162.

**Special case:** with 2 or 3 dishes we must still make two sections, so a section of 1 cannot be avoided. 2 dishes give 1 × 1 = 1 and 3 dishes give 1 × 2 = 2, which is `totalDishes - 1`. From 4 dishes onwards, the plan above always makes at least two sections by itself.


### Complexity

- **Time:** `O(n)`, the loop runs about `n / 3` times.
- **Space:** `O(1)`, just two variables.


### Java Code

```java
public class MaximumNumberOfComboMealsFromMenuSections {
    public MaximumNumberOfComboMealsFromMenuSections() {
    }

    public int maxComboMeals(int totalDishes) {
        // With 2 or 3 dishes we are forced to use a section of 1:
        // 2 dishes -> 1 x 1 = 1, 3 dishes -> 1 x 2 = 2
        if (totalDishes <= 3) {
            return totalDishes - 1;
        }

        int comboMeals = 1;
        int dishesLeft = totalDishes;

        // keep making sections of 3 while more than 4 dishes are left
        while (dishesLeft > 4) {
            comboMeals *= 3;
            dishesLeft -= 3;
        }

        // Now 2, 3 or 4 dishes are left.
        // 2 or 3 become one last section. 4 becomes two sections of 2, and 2 x 2 is also 4.
        return comboMeals * dishesLeft;
    }
}
```