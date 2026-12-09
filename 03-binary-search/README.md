# 03. Binary Search

> **Think of it like this:** Never flip through a dictionary one page at a time—**rip it open straight to the middle**, check if your word is earlier or later, and **throw away the ENTIRE wrong half** in one move!

---

## 1. Story 1: The "Guess My Number (1 to 100)" Game

Imagine I secretly pick the number **`73`** between `1` and `100`, and after every guess I only tell you **"Too Low!"**, **"Too High!"**, or **"Bingo!"**.

### The Slow Way (Checking 1 by 1)
*"Is it 1? Is it 2? Is it 3? ... Is it 73?"* → Takes **73 guesses**! (If the game was 1 to 1,000,000, it could take 1,000,000 guesses!)

### The Smart Way (Always Cut in HALF!)
Always guess the **exact middle** of whatever range is still alive:

```mermaid
flowchart TD
    G1["Range: 1 to 100<br/><b>Guess Middle: 50</b>"] -->|"50 is TOO LOW!<br/>🗑️ Throw away 1..50!"| G2["Range: 51 to 100<br/><b>Guess Middle: 75</b>"]
    G2 -->|"75 is TOO HIGH!<br/>🗑️ Throw away 75..100!"| G3["Range: 51 to 74<br/><b>Guess Middle: 62</b>"]
    G3 -->|"62 is TOO LOW!<br/>🗑️ Throw away 51..62!"| G4["Range: 63 to 74<br/><b>Guess Middle: 68</b>"]
    G4 -->|"68 is TOO LOW! → Guess 71 → Guess 73"| Win["🎉 BINGO: 73!<br/>Found in only <b>6 guesses</b>!"]
```

**Mind-blowing fact:** Cutting in half is SO powerful that even if I pick a secret number between **1 and 1,000,000**, you are GUARANTEED to find it in **at most 20 guesses**!

---

## 2. Story 2: Finding the "Switch Point" (Binary Search Beyond Finding Exact Numbers!)

What if the problem **isn't** asking you to find an exact number in an array?
Suppose you have a row of lightbulbs where all the left ones are **OFF (❌)** and all the right ones are **ON (✅)**:

`[ ❌,  ❌,  ❌,  ❌,  ✅,  ✅,  ✅ ]`

Someone asks: **"Find the VERY FIRST lightbulb that turns ON!"**

Look! You can STILL cut in half!
* Check the middle bulb:
  * If it is **❌ OFF** → Every bulb to its left is ALSO off! Throw away the left half (`left = mid + 1`).
  * If it is **✅ ON** → It *might* be the first one, OR an earlier one to its left is also ON! Save it and check left (`right = mid - 1`)!

```mermaid
flowchart LR
    B0["0: ❌"] --- B1["1: ❌"] --- B2["2: ❌"] --- B3["3: ❌<br/>Middle is OFF!<br/>🗑️ Trash left!"] --- B4["<b>4: ✅</b><br/>First ON!"] --- B5["5: ✅"] --- B6["6: ✅"]
```

**This single lightbulb trick solves SO MANY disguised problems:**
* **`35. Search Insert Position`:** Find the first spot where `nums[i] >= target`!
* **`69. Sqrt(x)`:** Test middle number `mid` — is `mid * mid <= x`? (Turns `1..x` into `[✅, ✅, ✅, ❌, ❌]`!)
* **`1351. Count Negatives`:** Find the first negative number in each sorted row!

---

## 3. Let's Solve 3 Real Problems Together (Interactive!)

### Problem 1 (Easy): Classic Binary Search (`704`)
**Question:** Find target **`9`** inside `[-1, 0, 3, 5, 9, 12]`.

<details>
  <summary><b>👆 Click here to watch the halves get thrown away</b></summary>
  <br/>
  <table>
    <thead>
      <tr>
        <th>Step</th>
        <th>Alive Range (<code>left..right</code>)</th>
        <th>Middle Index & Value</th>
        <th>Compare with <code>9</code></th>
        <th>Action</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b>1</b></td>
        <td><code>0 .. 5</code> (<code>[-1, 0, 3, 5, 9, 12]</code>)</td>
        <td><code>mid = 2</code> → <code>3</code></td>
        <td><code>3 &lt; 9</code> (Too Low!)</td>
        <td>Trash left half! <code>left = 3</code></td>
      </tr>
      <tr>
        <td><b>2</b></td>
        <td><code>3 .. 5</code> (<code>[5, 9, 12]</code>)</td>
        <td><code>mid = 4</code> → <code>9</code></td>
        <td><code>9 == 9</code> 🎉</td>
        <td><b>Found at index 4!</b></td>
      </tr>
    </tbody>
  </table>
</details>

---

### Problem 2 (Easy): Search Insert Position (`35`)
**Question:** Where should **`4`** be inserted into `[1, 3, 5, 6]` so it stays sorted?

<details>
  <summary><b>👆 Click here to see why <code>left</code> ALWAYS lands on the exact insert spot!</b></summary>
  <br/>
  <table>
    <thead>
      <tr>
        <th>Step</th>
        <th><code>left</code></th>
        <th><code>right</code></th>
        <th><code>mid</code> → Value</th>
        <th>Action</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b>1</b></td>
        <td><code>0</code></td>
        <td><code>3</code></td>
        <td><code>1</code> → <code>3</code></td>
        <td><code>3 &lt; 4</code> → <code>left = 2</code></td>
      </tr>
      <tr>
        <td><b>2</b></td>
        <td><code>2</code></td>
        <td><code>3</code></td>
        <td><code>2</code> → <code>5</code></td>
        <td><code>5 &gt; 4</code> → <code>right = 1</code></td>
      </tr>
      <tr>
        <td><b>Stop!</b></td>
        <td><b><code>2</code></b></td>
        <td><code>1</code></td>
        <td><code>left &gt; right</code> (Loop ends!)</td>
        <td>🎉 Return <b><code>left = 2</code></b> (Right between <code>3</code> and <code>5</code>!)</td>
      </tr>
    </tbody>
  </table>
</details>

---

### Problem 3 (Easy/Medium): Find Square Root Without `sqrt()` (`69. Sqrt(x)`)
**Question:** Find the whole-number square root of **`10`** (the biggest whole number whose square is at most `10`).

**Lightbulb View for `1..10`:**
`1*1=1 (✅)`, `2*2=4 (✅)`, `3*3=9 (✅)`, `4*4=16 (❌)`, `5*5=25 (❌)` ...
We just want the **LAST ✅**!

<details>
  <summary><b>👆 Click here to binary search the answer space for sqrt(10)</b></summary>
  <br/>
  <table>
    <thead>
      <tr>
        <th>Step</th>
        <th>Search Range</th>
        <th><code>mid</code></th>
        <th><code>mid * mid</code> vs <code>10</code></th>
        <th>Action</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b>1</b></td>
        <td><code>1 .. 10</code></td>
        <td><code>5</code></td>
        <td><code>25 &gt; 10</code> (❌ Too big!)</td>
        <td><code>right = 4</code></td>
      </tr>
      <tr>
        <td><b>2</b></td>
        <td><code>1 .. 4</code></td>
        <td><code>2</code></td>
        <td><code>4 &lt;= 10</code> (✅ Fits!)</td>
        <td>Save <code>ans = 2</code>, try bigger: <code>left = 3</code></td>
      </tr>
      <tr>
        <td><b>3</b></td>
        <td><code>3 .. 4</code></td>
        <td><code>3</code></td>
        <td><code>9 &lt;= 10</code> (✅ Fits!)</td>
        <td>Save <code>ans = 3</code>, try bigger: <code>left = 4</code></td>
      </tr>
      <tr>
        <td><b>4</b></td>
        <td><code>4 .. 4</code></td>
        <td><code>4</code></td>
        <td><code>16 &gt; 10</code> (❌ Too big!)</td>
        <td><code>right = 3</code> → Loop ends! Return <b><code>3</code> 🏆</b></td>
      </tr>
    </tbody>
  </table>
</details>

---

## 4. WAIT! When Do You NOT Use Binary Search? (Constraint Lock-In)

Binary Search has **ONE strict superpower rule**: You MUST be able to safely throw away half the choices!

Imagine a **shuffled dictionary** where `"Zebra"` is on page 3, `"Apple"` is on page 500, and `"Mango"` is on page 12.
If you open to the middle page and see `"Apple"`, does that tell you whether `"Mango"` is on the left or the right? **NO!** You cannot throw away either half!

```mermaid
flowchart TD
    Q1{"Is the input SORTED, OR does it have a clean<br/>[NO, NO, NO, YES, YES, YES] lightbulb split?"}
    Q1 -->|"YES!"| Q2{"Can you jump straight to the middle<br/>(Array / Number Range)?"}
    Q2 -->|"YES!"| YesBS["✅ USE BINARY SEARCH!<br/>Crazy fast O(log N)!"]
    Q2 -->|"NO (It's a Linked List!)"| NoBS1["❌ Can't jump to middle of a Linked List!<br/>Just scan in O(N) instead."]
    Q1 -->|"NO (Random / Messy order)"| NoBS2["❌ Binary Search WILL FAIL!<br/>Use a HashMap or linear scan (or sort first if allowed)."]
```

<details>
  <summary><b>🧠 Mini Quiz: Binary Search or Not? (Click to check!)</b></summary>
  <br/>
  <table>
    <thead>
      <tr>
        <th>Problem Clue</th>
        <th>Use Binary Search?</th>
        <th>Why?</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>"Find target in a <b>sorted</b> array in <b>O(log n)</b> time"</td>
        <td>✅ <b>YES</b></td>
        <td>"Sorted" + "O(log n)" is a giant neon sign screaming Binary Search!</td>
      </tr>
      <tr>
        <td>"Find target in an <b>unsorted</b> array (asked only once)"</td>
        <td>❌ <b>NO</b></td>
        <td>Sorting takes <code>O(N log N)</code>, which is SLOWER than just scanning once in <code>O(N)</code>!</td>
      </tr>
      <tr>
        <td>"Find the <b>minimum eating speed</b> so Koko finishes all bananas in H hours"</td>
        <td>✅ <b>YES (Lightbulb!)</b></td>
        <td>Speeds form <code>[Too Slow ❌, ❌, Fast Enough ✅, ✅]</code> — binary search the speed!</td>
      </tr>
    </tbody>
  </table>
</details>

---

## 5. Simple Python Code (Just Like the Stories)

### Pattern A: Exact Match (`704. Binary Search`)
```python
def binary_search(nums: list[int], target: int) -> int:
    left = 0
    right = len(nums) - 1

    while left <= right:
        mid = left + (right - left) // 2  # Exact middle!

        if nums[mid] == target:
            return mid                    # Bingo!
        elif nums[mid] < target:
            left = mid + 1                # Too low -> throw away left half
        else:
            right = mid - 1               # Too high -> throw away right half

    return -1  # Not found
```

### Pattern B: Lightbulb Switch Point — Find First `>= target` (`35. Search Insert Position`)
```python
def search_insert(nums: list[int], target: int) -> int:
    left = 0
    right = len(nums) - 1

    while left <= right:
        mid = left + (right - left) // 2

        if nums[mid] >= target:
            right = mid - 1   # Lightbulb is ON -> check if an earlier one is ON too
        else:
            left = mid + 1    # Lightbulb is OFF -> throw away left half

    return left  # Lands on the VERY FIRST ON lightbulb!
```

> ⚠️ **Top 2 Beginner Bugs to Watch Out For:**
> 1. Always move `left = mid + 1` or `right = mid - 1` (never `left = mid` inside `while left <= right`, or it can loop forever!).
> 2. Write `left + (right - left) // 2` as a good habit (avoids integer overflow in languages like Java/C++).

---

## 6. Your Practice Ladder (Easy → Hard)

1. [704. Binary Search](./problems/704-binary-search.md) — *Classic dictionary middle-rip*
2. [374. Guess Number Higher or Lower](./problems/374-guess-number-higher-or-lower.md) — *Literally the 1-to-N guessing game!*
3. [35. Search Insert Position](./problems/35-search-insert-position.md) — *Lightbulb boundary: first spot `>= target`*
4. [69. Sqrt(x)](./problems/69-sqrtx.md) — *Binary search on the answer space (no input array!)*
5. [1351. Count Negative Numbers in a Sorted Matrix](./problems/1351-count-negative-numbers-in-a-sorted-matrix.md) — *Find the first negative bulb in each row*

*(Great Medium follow-ups to add next: `33. Search in Rotated Sorted Array`, `153. Find Minimum in Rotated Sorted Array`, `875. Koko Eating Bananas`)*

---

## 7. Time & Space Explained Simply

Let's connect the official Big-O names straight back to our **Guess My Number** story:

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
      <td><b>Cutting the pile in half every turn</b></td>
      <td>How many times can you chop <code>N</code> in half before reaching 1? For 1,000 items, only <b>10 chops</b>! For 1,000,000 items, only <b>20 chops</b>!</td>
      <td><b><code>O(log N)</code> Time</b></td>
    </tr>
    <tr>
      <td><b>Extra memory used</b></td>
      <td>You only keep 3 sticky notes in your hand: <code>left</code>, <code>right</code>, and <code>mid</code>!</td>
      <td><b><code>O(1)</code> Space</b></td>
    </tr>
  </tbody>
</table>