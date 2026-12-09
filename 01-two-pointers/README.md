# 01. Two Pointers

> **Think of it like this:** Instead of using extra crates or checking every possible pair, just put **two (or three!) hands** on the line of items and move them smartly so you solve it in **one smooth pass** using **zero extra space**.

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
1. **Add them:** `$2 + $15 = $17` — **TOO EXPENSIVE!** Even with the cheapest toy (`$2`), `$15` is still too much, so `$15` is dead. **Move Right Hand left** (to `$11`).
2. **Add them:** `$2 + $11 = $13` — Still **TOO EXPENSIVE!** **Move Right Hand left** (to `$7`).
3. **Add them:** `$2 + $7 = $9` — **TOO CHEAP!** Even with the biggest toy left (`$7`), `$2` is too small, so `$2` is dead. **Move Left Hand right** (to `$4`).
4. **Add them:** `$4 + $7 = $11` — **EXACT MATCH!**

---

## 2. Story 2: Two Friends Cleaning a Lego Shelf (Scout & Stacker)

Imagine a shelf with **real toys** mixed with **junk rocks (`0`)**: `[ 0, 1, 0, 3, 12 ]`.
Your mom says: **"Push all the good toys neatly to the left and all the rocks to the right—NO second shelf allowed!"**

* **Scout (`read`):** Walks down the whole shelf checking every item.
* **Stacker (`write`):** Holds the next clean spot at the front. Whenever Scout finds a real toy, they swap it to Stacker's spot and Stacker steps right!

```mermaid
flowchart LR
    Scout["🕵️ Scout (read)<br/>Checks every item"] --> Check{"Toy or Rock?"}
    Check -->|"🪨 Rock (0)"| Skip["Ignore! Scout keeps walking."]
    Check -->|"🚗 Real Toy!"| Swap["Swap into 🏗️ Stacker's spot,<br/>then Stacker steps right!"]
```

---

## 3. FAMOUS NAMED ALGORITHM: Dutch National Flag (`75. Sort Colors`)

> **Why the name?** The flag of the Netherlands has **3 colored stripes**: Red (`0`), White (`1`), and Blue (`2`). Computer scientist **Edsger Dijkstra** invented a famous **3-Pointer** trick to sort any messy pile of 3 colors in **ONE single walk** with **ZERO extra buckets**!

### The Analogy: 3 Marble Zones on a Rug
Imagine a messy line of **Red (`0`)**, **White (`1`)**, and **Blue (`2`)** marbles: `[ 2, 0, 2, 1, 1, 0 ]`.
You divide the rug into **4 zones** using **3 hands**:
* **`low`:** Everything to the left of `low` is guaranteed **Red (`0`)**.
* **`mid` (The Inspector):** Looks at the current mystery marble!
* **`high`:** Everything to the right of `high` is guaranteed **Blue (`2`)**.

```mermaid
flowchart LR
    Z1["🔴 All 0s (Red)<br/>0 .. low-1"] --- Z2["⚪ All 1s (White)<br/>low .. mid-1"] --- Z3["❓ Unsorted Mystery<br/>mid .. high"] --- Z4["🔵 All 2s (Blue)<br/>high+1 .. end"]
```

### The 3 Simple Rules for Inspector `mid`:
1. **Sees Red (`0`):** Swap with `low`! Now both `low` and `mid` step right (`low += 1`, `mid += 1`).
2. **Sees White (`1`):** Already in the middle zone! Just step `mid` right (`mid += 1`).
3. **Sees Blue (`2`):** Swap with `high` and move `high` left (`high -= 1`)!
   * **CRITICAL TRAP:** Do **NOT** move `mid` yet! Why? Because the marble that just arrived from `high` is a **brand-new mystery marble** that `mid` hasn't inspected yet!

<details>
  <summary><b>👆 Click here to watch Dutch National Flag sort [2, 0, 2, 1, 1, 0]</b></summary>
  <br/>
  <table>
    <thead>
      <tr>
        <th>Step</th>
        <th>Array State</th>
        <th><code>low</code>, <code>mid</code>, <code>high</code></th>
        <th>Inspector <code>mid</code> Sees</th>
        <th>Action</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b>1</b></td>
        <td><code>[<b>2</b>, 0, 2, 1, 1, <b>0</b>]</code></td>
        <td><code>0, 0, 5</code></td>
        <td>🔵 <code>2</code></td>
        <td>Swap <code>mid</code> &amp; <code>high</code>. <code>high = 4</code> (Keep <code>mid = 0</code>!)</td>
      </tr>
      <tr>
        <td><b>2</b></td>
        <td><code>[<b>0</b>, 0, 2, 1, 1, 2]</code></td>
        <td><code>0, 0, 4</code></td>
        <td>🔴 <code>0</code></td>
        <td>Swap <code>low</code> &amp; <code>mid</code>. <code>low = 1, mid = 1</code></td>
      </tr>
      <tr>
        <td><b>3</b></td>
        <td><code>[0, <b>0</b>, 2, 1, 1, 2]</code></td>
        <td><code>1, 1, 4</code></td>
        <td>🔴 <code>0</code></td>
        <td>Swap <code>low</code> &amp; <code>mid</code>. <code>low = 2, mid = 2</code></td>
      </tr>
      <tr>
        <td><b>4</b></td>
        <td><code>[0, 0, <b>2</b>, 1, <b>1</b>, 2]</code></td>
        <td><code>2, 2, 4</code></td>
        <td>🔵 <code>2</code></td>
        <td>Swap <code>mid</code> &amp; <code>high</code>. <code>high = 3</code> (Keep <code>mid = 2</code>!)</td>
      </tr>
      <tr>
        <td><b>5</b></td>
        <td><code>[0, 0, <b>1</b>, 1, 2, 2]</code></td>
        <td><code>2, 2, 3</code></td>
        <td>⚪ <code>1</code></td>
        <td>White belongs in middle! <code>mid = 3</code></td>
      </tr>
      <tr>
        <td><b>6</b></td>
        <td><code>[0, 0, 1, <b>1</b>, 2, 2]</code></td>
        <td><code>2, 3, 3</code></td>
        <td>⚪ <code>1</code></td>
        <td>White belongs in middle! <code>mid = 4</code> &gt; <code>high</code> → <b>DONE!</b></td>
      </tr>
    </tbody>
  </table>
</details>

---

## 4. THE ICONIC FAMILY: 2Sum → 3Sum → 4Sum (K-Sum Ladder!)

Students memorize these as 3 separate problems—**DON'T!** They are literally the **EXACT SAME Toy Shelf trick** with extra "pinned fingers"!

```mermaid
flowchart TD
    S2["<b>2Sum Sorted (167)</b><br/>📌 Pin 0 numbers<br/>Run Left & Right Hands!<br/>Time: O(N)"]
    S3["<b>3Sum (15) &amp; 3Sum Closest (16)</b><br/>1. Sort the shelf!<br/>2. 📌 Pin 1 number (i)<br/>3. Run Left & Right Hands on the rest!<br/>Time: O(N^2)"]
    S4["<b>4Sum (18)</b><br/>1. Sort the shelf!<br/>2. 📌📌 Pin 2 numbers (i, j)<br/>3. Run Left & Right Hands on the rest!<br/>Time: O(N^3)"]
    S2 -->|"Add 1 outer loop"| S3
    S3 -->|"Add 1 more outer loop"| S4
```

### The Secret Sauce for 3Sum & 4Sum: "The Skip Twin Brothers Rule!"
Because the array is **sorted**, identical numbers (twins!) sit right next to each other: `[-1, -1, 0, 1, 2]`.
If you already checked pinned number `-1` (index 0), checking its twin `-1` (index 1) would produce the **exact same triplet again**!
* **Rule 1 (Outer Pin):** If `i > 0 and nums[i] == nums[i - 1]: continue` (Skip the twin!)
* **Rule 2 (Inner Match):** After finding a matching pair, slide `left` past any twins (`while nums[left] == nums[left - 1]: left += 1`)!

<details>
  <summary><b>👆 Click here to watch 3Sum solve [-1, 0, 1, 2, -1, -4] (Target = 0)</b></summary>
  <br/>
  <p><b>Step 1: Sort it!</b> → <code>[-4, -1, -1, 0, 1, 2]</code></p>
  <table>
    <thead>
      <tr>
        <th>Pinned <code>nums[i]</code></th>
        <th>Remaining Shelf (<code>left .. right</code>)</th>
        <th>Target for Two Hands (<code>0 - pin</code>)</th>
        <th>Pairs Found</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><code>-4</code> (spot 0)</td>
        <td><code>[-1, -1, 0, 1, 2]</code></td>
        <td><code>+4</code></td>
        <td>None (biggest pair <code>1 + 2 = 3 &lt; 4</code>)</td>
      </tr>
      <tr>
        <td><code>-1</code> (spot 1)</td>
        <td><code>[-1, 0, 1, 2]</code></td>
        <td><code>+1</code></td>
        <td><code>(-1, 2)</code> and <code>(0, 1)</code> → <b><code>[-1, -1, 2]</code></b> &amp; <b><code>[-1, 0, 1]</code></b>!</td>
      </tr>
      <tr>
        <td><code>-1</code> (spot 2)</td>
        <td><b>TWIN OF SPOT 1!</b></td>
        <td>—</td>
        <td>⏭️ <b>SKIPPED!</b> (Avoids duplicate <code>[-1, 0, 1]</code>!)</td>
      </tr>
      <tr>
        <td><code>0</code> (spot 3)</td>
        <td><code>[1, 2]</code></td>
        <td><code>0</code></td>
        <td>None (all remaining numbers are positive!)</td>
      </tr>
    </tbody>
  </table>
</details>

> **Quick Contrast (`1. Two Sum` vs `167. Two Sum II`):**
> * **Unsorted + need original indices (`1. Two Sum`)** → Use **HashMap** (sorting scrambles indices!).
> * **Sorted (`167`) or returning values (`15. 3Sum`, `18. 4Sum`)** → Sort + **Two Pointers**!

---

## 5. THE TWO ICONIC WATER PROBLEMS (Must-Know Classics!)

### Water Problem A (Medium): `11. Container With Most Water` — Two Wooden Walls
Imagine wooden planks of different heights sticking out of the ground: `[ 1, 8, 6, 2, 5, 4, 8, 3, 7 ]`.
Pick **two planks** to build a giant tank that holds the **most water**.

$$\text{Water} = \text{width} \times \min(\text{left wall}, \text{right wall})$$

**The Simple Rule:** Put Left Hand on wall `0` and Right Hand on the last wall (maximum width!).
Water ALWAYS spills over the **SHORTER wall**!
* If you move the **TALLER wall** inward, the tank gets *narrower* AND the short wall STILL caps the water height—you can **never** beat your current area!
* **Golden Rule:** Always move the **SHORTER wall** inward, praying to discover a taller wall!

<details>
  <summary><b>👆 Click here to trace [1, 8, 6, 2, 5, 4, 8, 3, 7]</b></summary>
  <br/>
  <table>
    <thead>
      <tr>
        <th>Left (Height)</th>
        <th>Right (Height)</th>
        <th>Width (<code>R - L</code>)</th>
        <th>Water Held</th>
        <th>Shorter Wall to Move</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><code>0</code> (ht <code>1</code>)</td>
        <td><code>8</code> (ht <code>7</code>)</td>
        <td><code>8</code></td>
        <td><code>8 * min(1, 7) = 8</code></td>
        <td>Left (<code>1</code>) is shorter → <code>L = 1</code></td>
      </tr>
      <tr>
        <td><code>1</code> (ht <code>8</code>)</td>
        <td><code>8</code> (ht <code>7</code>)</td>
        <td><code>7</code></td>
        <td><b><code>7 * min(8, 7) = 49</code> 🏆</b></td>
        <td>Right (<code>7</code>) is shorter → <code>R = 7</code></td>
      </tr>
      <tr>
        <td><code>1</code> (ht <code>8</code>)</td>
        <td><code>7</code> (ht <code>3</code>)</td>
        <td><code>6</code></td>
        <td><code>6 * min(8, 3) = 18</code></td>
        <td>Right (<code>3</code>) is shorter → <code>R = 6</code></td>
      </tr>
      <tr>
        <td><code>1</code> (ht <code>8</code>)</td>
        <td><code>6</code> (ht <code>8</code>)</td>
        <td><code>5</code></td>
        <td><code>5 * min(8, 8) = 40</code></td>
        <td>Tie! Move either → keeps shrinking...</td>
      </tr>
    </tbody>
  </table>
  <p><b>Maximum Water: <code>49</code> 🏆</b></p>
</details>

---

### Water Problem B (Hard Boss!): `42. Trapping Rain Water` — Rooftop Puddles
This looks terrifying until you see the **1-sentence secret**!

Imagine a city skyline of solid buildings: `[ 0, 1, 0, 2, 1, 0, 1, 3, 2, 1, 2, 1 ]`.
Rain pours down from the sky. **How many blocks of rain get trapped in the puddles between buildings?**

**Stand on ANY single building and look LEFT and RIGHT:**
How deep is the puddle right above your head?
1. Find the **TALLEST building anywhere to your LEFT** (`left_max`).
2. Find the **TALLEST building anywhere to your RIGHT** (`right_max`).
3. Rain fills up to whichever of those two giant walls is **SHORTER** (otherwise it spills off that side!), minus your own building's height!

$$\text{Puddle above me} = \min(\text{left\_max}, \text{right\_max}) - \text{my\_height}$$

```mermaid
flowchart LR
    LWall["🏢 Tallest Left Wall<br/>(left_max = 2)"] --- Me["🏠 Standing Here<br/>(height = 0)<br/>💧 Puddle = min(2, 3) - 0 = <b>2 drops!</b>"] --- RWall["🏙️ Tallest Right Wall<br/>(right_max = 3)"]
```

**Now the Two-Pointer Magic (Zero Extra Space!):**
Put `L` at the left end and `R` at the right end, keeping track of `left_max` and `right_max`.
* Suppose `left_max = 2` and `right_max = 3`.
* Notice **`left_max` is SMALLER** (`2 < 3`)!
* That means for the spot at `L`, we **ALREADY KNOW** the water level is capped by `left_max = 2` — even if there's an even taller skyscraper (`height = 100`) hiding somewhere in the middle to the right, `min(2, 100)` is STILL `2`!
* So **always process whichever side has the smaller max wall**, add `that_max - height`, and step inward!

<details>
  <summary><b>👆 Click here to trap rain on [3, 0, 2, 0, 4] step by step</b></summary>
  <br/>
  <table>
    <thead>
      <tr>
        <th>Step</th>
        <th><code>L</code> (ht) / <code>R</code> (ht)</th>
        <th><code>left_max</code> / <code>right_max</code></th>
        <th>Smaller Side</th>
        <th>Water Added</th>
        <th>Total Rain</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b>1</b></td>
        <td><code>L=0(3)</code>, <code>R=4(4)</code></td>
        <td><code>3</code> vs <code>4</code></td>
        <td>Left (<code>3 &lt; 4</code>)</td>
        <td><code>3 - 3 = 0</code> → <code>L = 1</code></td>
        <td><code>0</code></td>
      </tr>
      <tr>
        <td><b>2</b></td>
        <td><code>L=1(0)</code>, <code>R=4(4)</code></td>
        <td><code>3</code> vs <code>4</code></td>
        <td>Left (<code>3 &lt; 4</code>)</td>
        <td><code>3 - 0 = <b>3</b></code> 💧 → <code>L = 2</code></td>
        <td><code>3</code></td>
      </tr>
      <tr>
        <td><b>3</b></td>
        <td><code>L=2(2)</code>, <code>R=4(4)</code></td>
        <td><code>3</code> vs <code>4</code></td>
        <td>Left (<code>3 &lt; 4</code>)</td>
        <td><code>3 - 2 = <b>1</b></code> 💧 → <code>L = 3</code></td>
        <td><code>4</code></td>
      </tr>
      <tr>
        <td><b>4</b></td>
        <td><code>L=3(0)</code>, <code>R=4(4)</code></td>
        <td><code>3</code> vs <code>4</code></td>
        <td>Left (<code>3 &lt; 4</code>)</td>
        <td><code>3 - 0 = <b>3</b></code> 💧 → <code>L = 4</code></td>
        <td><b><code>7</code> 🏆</b></td>
      </tr>
    </tbody>
  </table>
  <p>Check visually: Above <code>0</code> holds 3, above <code>2</code> holds 1, above <code>0</code> holds 3 → <code>3 + 1 + 3 = 7</code>!</p>
</details>

---

## 6. WAIT! When Do You Use Two Pointers vs. HashMap? (Constraint Lock-In)

```mermaid
flowchart TD
    Q1{"Are the items ALREADY SORTED<br/>(or palindrome / 3-color / water walls / in-place cleanup)?"}
    Q1 -->|"YES!"| TP["✅ USE TWO POINTERS!<br/>Zero extra crates needed!"]
    Q1 -->|"NO (Messy / Unsorted)"| Q2{"Do you need the ORIGINAL<br/>index positions?"}
    Q2 -->|"YES (like 1. Two Sum)"| HM["📦 USE A HASHMAP!<br/>(Sorting scrambles indices!)"]
    Q2 -->|"NO (only need values, like 3Sum/4Sum)"| SortTP["🔀 SORT IT FIRST,<br/>then use Two Pointers!"]
```

---

## 7. Simple Python Code (Just Like the Stories)

### Pattern A: Dutch National Flag (`75. Sort Colors`)
```python
def sort_colors(nums: list[int]) -> None:
    low, mid, high = 0, 0, len(nums) - 1

    while mid <= high:
        if nums[mid] == 0:                                  # Red -> front!
            nums[low], nums[mid] = nums[mid], nums[low]
            low += 1
            mid += 1
        elif nums[mid] == 1:                                # White -> stay middle!
            mid += 1
        else:                                               # Blue -> back!
            nums[mid], nums[high] = nums[high], nums[mid]
            high -= 1                                       # Don't move mid yet!
```

### Pattern B: 3Sum (`15. 3Sum`)
```python
def three_sum(nums: list[int]) -> list[list[int]]:
    nums.sort()
    result = []

    for i in range(len(nums) - 2):
        if i > 0 and nums[i] == nums[i - 1]:  # Skip twin brother!
            continue

        left, right = i + 1, len(nums) - 1
        while left < right:
            total = nums[i] + nums[left] + nums[right]
            if total == 0:
                result.append([nums[i], nums[left], nums[right]])
                left += 1
                while left < right and nums[left] == nums[left - 1]:
                    left += 1                 # Skip twin brother!
            elif total < 0:
                left += 1
            else:
                right -= 1

    return result
```

### Pattern C: Trapping Rain Water (`42. Trapping Rain Water`)
```python
def trap(height: list[int]) -> int:
    if not height:
        return 0

    left, right = 0, len(height) - 1
    left_max, right_max = height[left], height[right]
    water = 0

    while left < right:
        if left_max < right_max:
            left += 1
            left_max = max(left_max, height[left])
            water += left_max - height[left]
        else:
            right -= 1
            right_max = max(right_max, height[right])
            water += right_max - height[right]

    return water
```

---

## 8. Your Practice Ladder (Easy → Hard)

### Stage 1: Easy Warm-Ups
1. [344. Reverse String](./problems/344-reverse-string.md) — *Swap Left & Right hands until they meet*
2. [345. Reverse Vowels of a String](./problems/345-reverse-vowels-of-a-string.md) — *Only swap when both hands touch vowels*
3. [125. Valid Palindrome](./problems/125-valid-palindrome.md) — *Fold the word inward*
4. [680. Valid Palindrome II](./problems/680-valid-palindrome-ii.md) — *Allowed to erase 1 bad letter*
5. [27. Remove Element](./problems/27-remove-element.md) — *Basic Scout & Stacker*
6. [283. Move Zeroes](./problems/283-move-zeroes.md) — *Scout & Stacker with swaps*
7. [26. Remove Duplicates from Sorted Array](./problems/26-remove-duplicates-from-sorted-array.md) — *Stacker keeps only new numbers*

### Stage 2: Medium Interview Favorites (Named & K-Sum Classics!)
8. [80. Remove Duplicates from Sorted Array II](./problems/80-remove-duplicates-from-sorted-array-ii.md) — *Stacker allows up to 2 copies*
9. [167. Two Sum II](./problems/167-two-sum-ii-input-array-is-sorted.md) — *2Sum Sorted Toy Shelf*
10. [15. 3Sum](./problems/15-3sum.md) — *Pin 1 + Two Hands + Skip Twins*
11. [16. 3Sum Closest](./problems/16-3sum-closest.md) — *Pin 1 + keep sum closest to target*
12. [18. 4Sum](./problems/18-4sum.md) — *Pin 2 + Two Hands + Skip Twins*
13. [75. Sort Colors](./problems/75-sort-colors.md) — **Dutch National Flag Algorithm!**
14. [19. Remove Nth Node From End of List](./problems/19-remove-nth-node-from-end-of-list.md) — *Give one friend an N-step head start*
15. [11. Container With Most Water](./problems/11-container-with-most-water.md) — *Two Wooden Walls (always move shorter wall)*

### Stage 3: Hard Boss
16. [42. Trapping Rain Water](./problems/42-trapping-rain-water.md) — *Rooftop Puddles with `left_max` & `right_max`*

---

## 9. Time & Space Explained Simply

<table>
  <thead>
    <tr>
      <th>Problem / Pattern</th>
      <th>What It Means in Our Story</th>
      <th>Big-O Time</th>
      <th>Big-O Space</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>Two Sum II / Dutch Flag / Water Problems</b></td>
      <td>Hands move inward and never walk backward — at most <code>N</code> total steps!</td>
      <td><code>O(N)</code></td>
      <td><code>O(1)</code></td>
    </tr>
    <tr>
      <td><b>3Sum / 3Sum Closest</b></td>
      <td>Pin each of the <code>N</code> items, then run <code>O(N)</code> Two Hands for each pin.</td>
      <td><code>O(N^2)</code></td>
      <td><code>O(1)</code> extra</td>
    </tr>
    <tr>
      <td><b>4Sum</b></td>
      <td>Pin 2 items (<code>N^2</code> pairs), then run <code>O(N)</code> Two Hands for each pair.</td>
      <td><code>O(N^3)</code></td>
      <td><code>O(1)</code> extra</td>
    </tr>
  </tbody>
</table>