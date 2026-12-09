# 01. Two Pointers

> **Think of it like this:** Instead of using extra crates or checking every possible pair, just put **two hands** on the line of items and move them smartly so you solve it in **one smooth pass** using **zero extra space**.

---

## 1. Story 1: Two Hands on a Sorted Toy Shelf (Opposite Ends)

Imagine a toy store shelf where toys are lined up neatly from **cheapest ($2)** on the left to **most expensive ($15)** on the right:

`[ $2 ,  $4 ,  $7 ,  $11 ,  $15 ]`

You walk in with an **$11 bill** and want to buy **two toys** that cost **exactly $11**.

### The Slow Way (No Trick)
Try `$2` with `$4`, then `$2` with `$7`, then `$2` with `$11`, then `$2` with `$15`... then try `$4` with `$7`... way too much work!

### The Smart Way (Two Hands!)
Put your **Left Hand (`L`)** on the cheapest toy (`$2`) and your **Right Hand (`R`)** on the most expensive toy (`$15`):

```mermaid
flowchart LR
    subgraph Shelf["Sorted Toy Shelf  (Goal = $11)"]
        direction LR
        T1["👈 Left Hand<br/><b>$2</b>"] --- T2["$4"] --- T3["$7"] --- T4["$11"] --- T5["👉 Right Hand<br/><b>$15</b>"]
    end
```

Now look at the magic rule:
1. **Add them:** `$2 + $15 = $17`. That is **TOO EXPENSIVE** (over `$11`).
   * Think about `$15`: even when paired with the **cheapest** toy in the entire store (`$2`), it is *still* too expensive! So `$15` can **NEVER** be part of the answer.
   * **Move Right Hand 1 step left** (to `$11`) to make the total smaller!
2. **Add them:** `$2 + $11 = $13`. Still **TOO EXPENSIVE**!
   * **Move Right Hand 1 step left** (to `$7`).
3. **Add them:** `$2 + $7 = $9`. Now it is **TOO CHEAP** (under `$11`).
   * Think about `$2`: even with the biggest toy left (`$7`), it is *still* too cheap! So `$2` can **NEVER** work!
   * **Move Left Hand 1 step right** (to `$4`) to make the total bigger!
4. **Add them:** `$4 + $7 = $11`. **EXACT MATCH! 🎉**

Every single step safely threw away an impossible toy without ever looking back!

---

## 2. Story 2: Two Friends Cleaning a Messy Lego Shelf (Same Direction)

Now imagine a shelf with **real toys** mixed with **junk rocks (`0`)**:

`[ 🪨0 , 🚗1 , 🪨0 , 🚂3 , 🚀12 ]`

Your mom says: **"Push all the good toys neatly to the left and all the rocks to the right—and you are NOT allowed to use a second shelf!"**

Here is how **two friends** team up, both walking from left to right:
* **Scout (`read`):** Walks down the whole shelf inspecting every single item one by one.
* **Stacker (`write`):** Stands at the front holding the next clean spot for a good toy.

```mermaid
flowchart LR
    Scout["🕵️ Scout (read)<br/>Looks at every item"] -->|"Is it a real toy?"| Check{"Toy or Rock?"}
    Check -->|"🪨 Rock (0)"| Skip["Ignore it! Scout keeps walking."]
    Check -->|"🚗 Real Toy!"| Swap["Hand it to 🏗️ Stacker (write),<br/>swap spots, and Stacker steps right!"]
```

---

## 3. Let's Solve 3 Real Problems Together (Interactive!)

### Problem 1 (Easy): Is `"RACECAR"` a Palindrome? (Opposite Ends)
**Question:** Does a word read the exact same forward and backward?

**The Analogy:** Put one finger on the **first letter** and one finger on the **last letter**. Compare them, then slide both fingers 1 step inward—like folding a sheet of paper in half!

<details>
  <summary><b>👆 Click here to watch both fingers fold "RACECAR"</b></summary>
  <br/>
  <table>
    <thead>
      <tr>
        <th>Step</th>
        <th>Word State</th>
        <th>Compare</th>
        <th>Action</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b>1</b></td>
        <td><code><b>[R]</b> A C E C A <b>[R]</b></code></td>
        <td><code>'R' == 'R'</code> ✅</td>
        <td>Slide both fingers inward</td>
      </tr>
      <tr>
        <td><b>2</b></td>
        <td><code>R <b>[A]</b> C E C <b>[A]</b> R</code></td>
        <td><code>'A' == 'A'</code> ✅</td>
        <td>Slide both fingers inward</td>
      </tr>
      <tr>
        <td><b>3</b></td>
        <td><code>R A <b>[C]</b> E <b>[C]</b> A R</code></td>
        <td><code>'C' == 'C'</code> ✅</td>
        <td>Fingers meet at <code>'E'</code> → <b>Palindrome! 🎉</b></td>
      </tr>
    </tbody>
  </table>
</details>

---

### Problem 2 (Easy): Move Zeroes (Scout & Stacker)
**Question:** Move all `0`s to the back of `[0, 1, 0, 3, 12]` while keeping `[1, 3, 12]` in order.

<details>
  <summary><b>👆 Click here to watch Scout & Stacker clean the shelf</b></summary>
  <br/>
  <table>
    <thead>
      <tr>
        <th>Step</th>
        <th>Scout Sees</th>
        <th>Action</th>
        <th>Shelf State</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b>1</b></td>
        <td><code>0</code> (spot 0)</td>
        <td>Rock! Skip it.</td>
        <td><code>[ 0, 1, 0, 3, 12 ]</code> (Stacker waits at spot 0)</td>
      </tr>
      <tr>
        <td><b>2</b></td>
        <td><code>1</code> (spot 1)</td>
        <td>Real toy! Swap with Stacker (spot 0), Stacker steps to 1.</td>
        <td><code>[ <b>1</b>, 0, 0, 3, 12 ]</code></td>
      </tr>
      <tr>
        <td><b>3</b></td>
        <td><code>0</code> (spot 2)</td>
        <td>Rock! Skip it.</td>
        <td><code>[ 1, 0, 0, 3, 12 ]</code> (Stacker waits at spot 1)</td>
      </tr>
      <tr>
        <td><b>4</b></td>
        <td><code>3</code> (spot 3)</td>
        <td>Real toy! Swap with Stacker (spot 1), Stacker steps to 2.</td>
        <td><code>[ 1, <b>3</b>, 0, 0, 12 ]</code></td>
      </tr>
      <tr>
        <td><b>5</b></td>
        <td><code>12</code> (spot 4)</td>
        <td>Real toy! Swap with Stacker (spot 2), Stacker steps to 3.</td>
        <td><code>[ 1, 3, <b>12</b>, 0, 0 ]</code> ✅ Clean!</td>
      </tr>
    </tbody>
  </table>
</details>

---

### Problem 3 (Medium): Container With Most Water — The Two Wooden Walls
**Question:** You have wooden walls of different heights. Pick two walls to hold the most water between them.

**The Simple Rule:**
Imagine pouring water between a **tall wall (height 8)** and a **short wall (height 3)**.
Where does the water spill over? **Over the SHORT wall (height 3)!**
* If you move the **tall wall** inward, the bucket gets *narrower*, and the short wall STILL caps the water at height 3. You can **never** hold more water that way!
* **Golden Rule:** Always move the **shorter wall** inward to hope for a taller wall!

---

## 4. WAIT! When Do You Use Two Pointers vs. HashMap? (Constraint Lock-In)

Always check whether your items are **sorted** and whether you are allowed to rearrange them!

```mermaid
flowchart TD
    Q1{"Are the items ALREADY SORTED<br/>(or is it a palindrome / in-place cleanup)?"}
    Q1 -->|"YES!"| TP["✅ USE TWO POINTERS!<br/>Zero extra crates needed!"]
    Q1 -->|"NO (Messy / Unsorted)"| Q2{"Do you need the ORIGINAL<br/>index positions?"}
    Q2 -->|"YES (like Two Sum)"| HM["📦 USE A HASHMAP!<br/>(Sorting would scramble indices!)"]
    Q2 -->|"NO (only need values, like 3Sum)"| SortTP["🔀 SORT IT FIRST,<br/>then use Two Pointers!"]
```

<details>
  <summary><b>🧠 Mini Quiz: Two Pointers or HashMap? (Click to check!)</b></summary>
  <br/>
  <table>
    <thead>
      <tr>
        <th>Problem Clue</th>
        <th>Best Tool</th>
        <th>Why?</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>"Given a <b>sorted</b> array, find two numbers that add to 11"</td>
        <td><b>Two Pointers (Opposite Ends)</b></td>
        <td>Sorted = Toy Shelf trick! No extra space needed.</td>
      </tr>
      <tr>
        <td>"Given an <b>unsorted</b> array, return original indices of two numbers summing to 11"</td>
        <td><b>HashMap</b></td>
        <td>If you sort it, the original indices get scrambled!</td>
      </tr>
      <tr>
        <td>"Remove duplicates from a sorted array <b>in-place</b> (no extra array)"</td>
        <td><b>Two Pointers (Scout & Stacker)</b></td>
        <td>"In-place" is the #1 clue for Scout & Stacker!</td>
      </tr>
      <tr>
        <td>"Find <b>three</b> numbers that sum to 0 (return the numbers, not indices)"</td>
        <td><b>Sort + Two Pointers</b></td>
        <td>Pin 1 number, then run the Toy Shelf trick on the rest!</td>
      </tr>
    </tbody>
  </table>
</details>

---

## 5. Simple Python Code (Just Like the Stories)

### Pattern A: Two Hands on a Sorted Shelf (Opposite Ends)
```python
def two_sum_sorted(prices: list[int], budget: int) -> list[int]:
    left = 0
    right = len(prices) - 1

    while left < right:
        total = prices[left] + prices[right]

        if total == budget:
            return [left, right]     # Exact match!
        elif total > budget:
            right -= 1               # Too expensive -> move right hand left
        else:
            left += 1                # Too cheap -> move left hand right

    return []
```

### Pattern B: Scout & Stacker (Move Zeroes In-Place)
```python
def move_zeroes(nums: list[int]) -> None:
    stacker = 0  # Next clean spot for a real toy

    for scout in range(len(nums)):
        if nums[scout] != 0:  # Scout found a real toy!
            nums[stacker], nums[scout] = nums[scout], nums[stacker]
            stacker += 1      # Stacker moves to next clean spot
```

---

## 6. Your Practice Ladder (Easy → Hard)

### Stage 1: Easy Warm-Ups
1. [344. Reverse String](./problems/344-reverse-string.md) — *Swap Left & Right hands until they meet*
2. [345. Reverse Vowels of a String](./problems/345-reverse-vowels-of-a-string.md) — *Only swap when both hands touch vowels*
3. [125. Valid Palindrome](./problems/125-valid-palindrome.md) — *Fold the word inward, skipping spaces/symbols*
4. [680. Valid Palindrome II](./problems/680-valid-palindrome-ii.md) — *Allowed to erase 1 bad letter*
5. [27. Remove Element](./problems/27-remove-element.md) — *Basic Scout & Stacker*
6. [283. Move Zeroes](./problems/283-move-zeroes.md) — *Scout & Stacker with swaps*
7. [26. Remove Duplicates from Sorted Array](./problems/26-remove-duplicates-from-sorted-array.md) — *Stacker only accepts brand-new numbers*

### Stage 2: Medium Interview Favorites
8. [80. Remove Duplicates from Sorted Array II](./problems/80-remove-duplicates-from-sorted-array-ii.md) — *Stacker allows up to 2 copies*
9. [167. Two Sum II](./problems/167-two-sum-ii-input-array-is-sorted.md) — *The Sorted Toy Shelf classic*
10. [15. 3Sum](./problems/15-3sum.md) — *Pin 1 toy, then use Two Hands on the rest*
11. [16. 3Sum Closest](./problems/16-3sum-closest.md) — *Keep the total closest to your budget*
12. [18. 4Sum](./problems/18-4sum.md) — *Pin 2 toys, then use Two Hands*
13. [75. Sort Colors](./problems/75-sort-colors.md) — *Three hands sorting 0s, 1s, and 2s*
14. [19. Remove Nth Node From End of List](./problems/19-remove-nth-node-from-end-of-list.md) — *Give one friend an N-step head start*
15. [11. Container With Most Water](./problems/11-container-with-most-water.md) — *Always move the shorter wooden wall*

### Stage 3: Hard Boss
16. [42. Trapping Rain Water](./problems/42-trapping-rain-water.md) — *Remember the tallest wall seen from left and right*

---

## 7. Time & Space Explained Simply

Let's connect the official Big-O names straight back to our **Toy Shelf** and **Scout & Stacker** stories:

<table>
  <thead>
    <tr>
      <th>Concept</th>
      <th>What It Means in Our Story</th>
      <th>Big-O Name</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>Walking across the shelf once</b></td>
      <td>Your left & right hands move inward and never walk backward. Together they touch at most <code>N</code> toys!</td>
      <td><b><code>O(N)</code> Time</b></td>
    </tr>
    <tr>
      <td><b>If you had to sort a messy shelf first</b></td>
      <td>Organizing a messy shelf takes a bit of extra sorting time before Two Hands can run.</td>
      <td><b><code>O(N log N)</code> Time</b></td>
    </tr>
    <tr>
      <td><b>Extra crates or tables bought</b></td>
      <td><b>ZERO!</b> You only used your two hands (<code>left</code> and <code>right</code>)!</td>
      <td><b><code>O(1)</code> Space</b></td>
    </tr>
  </tbody>
</table>