# 02. Sliding Window

> **Think of it like this:** When checking groups of items sitting **side-by-side**, don't recount the whole group from scratch every time you move one step—just **drop the item falling off the back** and **add the new item stepping in the front**!

---

## 1. Story 1: The Cardboard Cutout Window (Fixed Size)

Imagine a row of **6 candy jars** on a kitchen counter, each labeled with how many jellybeans are inside:

`[ 2,  1,  5,  1,  3,  2 ]`

Your friend says: **"Find 3 jars sitting RIGHT NEXT TO EACH OTHER that hold the most jellybeans!"**

### The Slow Way (Recounting Everything)
* Look at jars 1, 2, 3 → count `2 + 1 + 5 = 8`.
* Shift over 1 jar → count `1 + 5 + 1 = 7`.
* Shift over 1 jar → count `5 + 1 + 3 = 9`.
*(If your window was 1,000 jars wide, recounting 1,000 jars every single step would take forever!)*

### The Smart Way (The Cardboard Cutout!)
Cut a **3-jar hole** in a piece of cardboard and lay it over the first 3 jars:

```mermaid
flowchart LR
    subgraph Step1["Window Position 1:  Sum = 8"]
        direction LR
        A1["<b>[ 🍬 2 ]</b>"] --- A2["<b>[ 🍬 1 ]</b>"] --- A3["<b>[ 🍬 5 ]</b>"] --- A4["🍬 1"] --- A5["🍬 3"]
    end

    subgraph Step2["Slide cardboard 1 step right!"]
        direction LR
        B1["🍬 2<br/>👋 <b>Drops out (-2)</b>"] --- B2["<b>[ 🍬 1 ]</b><br/>Stayed!"] --- B3["<b>[ 🍬 5 ]</b><br/>Stayed!"] --- B4["<b>[ 🍬 1 ]</b><br/>🆕 <b>Slides in (+1)</b>"] --- B5["🍬 3"]
    end

    Step1 -->|"Don't recount 1 + 5!<br/>Just: 8 - 2 + 1 = 7!"| Step2
```

**Look at jars `1` and `5`!** They NEVER left the cardboard frame!
Why add them all over again?
1. Subtract the jar that slipped out the left (`- 2`).
2. Add the new jar that entered on the right (`+ 1`).
3. Done in **2 tiny math steps**, even if the window is a million jars wide!

---

## 2. Story 2: The Hungry Caterpillar (Variable Size)

What if the problem **doesn't** tell you the window size?
Suppose you have a line of fruit candies: `🍓 🍌 🍇 🍌 🥝` and you want the **longest streak with NO duplicate flavors**!

Imagine a **stretchy caterpillar** crawling across the candies:
1. **Head (`right`) stretches forward** to eat the next candy.
2. **Check tummy:** Is everything inside still allowed?
   * **Happy tummy?** Measure how long the caterpillar is!
   * **Tummy ache (duplicate flavor!)?** Pull the **Tail (`left`)** forward, spitting out candies from the back until the tummy ache goes away!

```mermaid
flowchart TD
    Start["🐛 Caterpillar crawls right:<br/>Head eats next candy (right += 1)"] --> Check{"Did eating this break<br/>the rule? (Tummy ache?)"}
    Check -->|"❌ YES! Rule broken!"| Shrink["Pull Tail forward (left += 1)<br/>spit out back candy until rule is fixed!"]
    Shrink --> Check
    Check -->|"✅ NO! Tummy is happy!"| Record["📏 Measure caterpillar length:<br/>right - left + 1"]
```

---

## 3. Let's Solve 3 Real Problems Together (Interactive!)

### Problem 1 (Easy): Best 3 Neighboring Jars (Cardboard Cutout)
**Question:** In `[2, 1, 5, 1, 3, 2]`, what is the maximum sum of any **3 jars side-by-side**?

<details>
  <summary><b>👆 Click here to slide the cardboard window across all jars</b></summary>
  <br/>
  <table>
    <thead>
      <tr>
        <th>Window Sees</th>
        <th>Smart Math</th>
        <th>Current Sum</th>
        <th>Best So Far</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><code><b>[ 2, 1, 5 ]</b> 1, 3, 2</code></td>
        <td>First window: <code>2 + 1 + 5</code></td>
        <td><code>8</code></td>
        <td><code>8</code></td>
      </tr>
      <tr>
        <td><code>2 <b>[ 1, 5, 1 ]</b> 3, 2</code></td>
        <td><code>8 - 2 + 1</code></td>
        <td><code>7</code></td>
        <td><code>8</code></td>
      </tr>
      <tr>
        <td><code>2, 1 <b>[ 5, 1, 3 ]</b> 2</code></td>
        <td><code>7 - 1 + 3</code></td>
        <td><code>9</code></td>
        <td><b><code>9</code> 🏆</b></td>
      </tr>
      <tr>
        <td><code>2, 1, 5 <b>[ 1, 3, 2 ]</b></code></td>
        <td><code>9 - 5 + 2</code></td>
        <td><code>6</code></td>
        <td><b><code>9</code> 🏆</b></td>
      </tr>
    </tbody>
  </table>
</details>

---

### Problem 2 (Medium): Longest Streak Without Duplicate Letters (`"abca"`) — Hungry Caterpillar
**Question:** Find the length of the longest substring with all unique letters in `"abca"`.

<details>
  <summary><b>👆 Click here to watch the caterpillar crawl across "abca"</b></summary>
  <br/>
  <table>
    <thead>
      <tr>
        <th>Step</th>
        <th>Caterpillar</th>
        <th>Tummy Contents</th>
        <th>Tummy Happy?</th>
        <th>Best Length</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b>1</b></td>
        <td><code><b>[ a ]</b> b c a</code></td>
        <td><code>{a}</code></td>
        <td>✅ Happy</td>
        <td><code>1</code></td>
      </tr>
      <tr>
        <td><b>2</b></td>
        <td><code><b>[ a b ]</b> c a</code></td>
        <td><code>{a, b}</code></td>
        <td>✅ Happy</td>
        <td><code>2</code></td>
      </tr>
      <tr>
        <td><b>3</b></td>
        <td><code><b>[ a b c ]</b> a</code></td>
        <td><code>{a, b, c}</code></td>
        <td>✅ Happy</td>
        <td><b><code>3</code> 🏆</b></td>
      </tr>
      <tr>
        <td><b>4a</b></td>
        <td><code><b>[ a b c a ]</b></code></td>
        <td>Two <code>'a'</code>s!</td>
        <td>🤢 <b>Tummy ache!</b> Pull tail forward!</td>
        <td>—</td>
      </tr>
      <tr>
        <td><b>4b</b></td>
        <td><code>a <b>[ b c a ]</b></code></td>
        <td><code>{b, c, a}</code></td>
        <td>✅ Fixed!</td>
        <td><b><code>3</code> 🏆</b></td>
      </tr>
    </tbody>
  </table>
</details>

---

### Problem 3 (Medium): Smallest Group With Sum ≥ 7 (Squeezing Caterpillar!)
**Question:** Given `[2, 3, 1, 2, 4, 3]` and goal **`7`**, find the **SHORTEST** neighboring group whose sum is at least `7`.

**The Flip in Thinking:**
* Before (Longest), we shrank when the tummy was **BROKEN** (to fix it).
* Now (Shortest), we stretch until the caterpillar is **FULL (`sum >= 7`)**, and then **keep pulling the tail in WHILE it is still full** to see how tiny we can make it!

<table>
  <thead>
    <tr>
      <th>What Are You Looking For?</th>
      <th>When Do You Pull the Tail (<code>left += 1</code>)?</th>
      <th>When Do You Measure?</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>LONGEST</b> valid window</td>
      <td>Pull tail while window is <b>BROKEN</b> (fix tummy ache)</td>
      <td><b>AFTER</b> the <code>while</code> loop (tummy is safe!)</td>
    </tr>
    <tr>
      <td><b>SHORTEST</b> valid window</td>
      <td>Pull tail while window is <b>VALID</b> (squeeze as small as possible!)</td>
      <td><b>INSIDE</b> the <code>while</code> loop (before squeezing breaks it!)</td>
    </tr>
  </tbody>
</table>

---

## 4. WAIT! When Do You NOT Use Sliding Window? (Constraint Lock-In)

There are **TWO huge traps** where Sliding Window breaks! Check these constraints before writing code:

1. **Trap 1 — Items MUST Be Side-by-Side (Contiguous):**
   Sliding Window only works on **subarrays** or **substrings** (neighbors sitting next to each other). If you are allowed to skip around and cherry-pick items from anywhere in the list (*subsequence*), a window cannot cover them!
2. **Trap 2 — Negative Numbers Break the Caterpillar!**
   Imagine a jar containing **`-5` jellybeans** (a candy thief!).
   Suppose your caterpillar has sum `10` (too big!) and pulls its tail forward to spit out `-5`.
   What is `10 - (-5)`? **`15`!** Shrinking the caterpillar actually made its sum **BIGGER** instead of smaller! Everything becomes unpredictable!

```mermaid
flowchart TD
    Q1{"Are the items SIDE-BY-SIDE<br/>(subarray / substring)?"}
    Q1 -->|"NO (can pick from anywhere)"| NoSW1["❌ NOT Sliding Window!<br/>(Try HashMap, Two Pointers, or DP)"]
    Q1 -->|"YES!"| Q2{"Is window size FIXED (size k),<br/>or are all numbers POSITIVE?"}
    Q2 -->|"YES (Fixed size k OR all positive)"| YesSW["✅ USE SLIDING WINDOW!"]
    Q2 -->|"NO (Variable size + NEGATIVE numbers!)"| NoSW2["❌ Caterpillar breaks on negatives!<br/>Use Prefix Sum + HashMap instead!"]
```

<details>
  <summary><b>🧠 Mini Quiz: Sliding Window or Not? (Click to check!)</b></summary>
  <br/>
  <table>
    <thead>
      <tr>
        <th>Problem Clue</th>
        <th>Use Sliding Window?</th>
        <th>Why?</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>"Max average of any <b>contiguous subarray of size k</b>" (even with negatives)</td>
        <td>✅ <b>YES (Fixed Frame)</b></td>
        <td>Fixed size <code>k</code> always slides 1 step at a time, so negatives are totally fine!</td>
      </tr>
      <tr>
        <td>"<b>Shortest</b> subarray of <b>positive</b> numbers with sum ≥ 7"</td>
        <td>✅ <b>YES (Caterpillar)</b></td>
        <td>Contiguous + all positive numbers = shrinking always lowers the sum!</td>
      </tr>
      <tr>
        <td>"Count subarrays with sum == 7" (array contains <b>negative numbers</b>)</td>
        <td>❌ <b>NO</b></td>
        <td>Negative numbers break variable-size shrinking! Use <b>Prefix Sum + HashMap</b>.</td>
      </tr>
      <tr>
        <td>"Longest substring with at most 2 different fruits"</td>
        <td>✅ <b>YES (Caterpillar)</b></td>
        <td>Contiguous + shrinking always removes fruits (never adds fruits!).</td>
      </tr>
    </tbody>
  </table>
</details>

---

## 5. Simple Python Code (Just Like the Stories)

### Pattern A: Cardboard Cutout (Fixed Size `k`)
```python
def max_jellybeans(jars: list[int], k: int) -> int:
    window_sum = sum(jars[:k])      # Count the very first k jars
    best = window_sum

    for right in range(k, len(jars)):
        window_sum += jars[right]       # Add new jar sliding in on the right
        window_sum -= jars[right - k]   # Subtract old jar dropping out on the left
        best = max(best, window_sum)

    return best
```

### Pattern B: Hungry Caterpillar — LONGEST Window
```python
def longest_unique_streak(s: str) -> int:
    left = 0
    tummy = set()
    best = 0

    for right in range(len(s)):
        # If eating s[right] causes a tummy ache, pull tail forward!
        while s[right] in tummy:
            tummy.remove(s[left])
            left += 1

        tummy.add(s[right])                  # Safely eat new letter
        best = max(best, right - left + 1)   # Measure caterpillar length

    return best
```

### Pattern C: Squeezing Caterpillar — SHORTEST Window
```python
def shortest_subarray_at_least(target: int, nums: list[int]) -> int:
    left = 0
    window_sum = 0
    best = float("inf")

    for right in range(len(nums)):
        window_sum += nums[right]            # Head eats next number

        # Caterpillar is FULL! Squeeze tail to see how tiny it can get!
        while window_sum >= target:
            best = min(best, right - left + 1)
            window_sum -= nums[left]
            left += 1

    return 0 if best == float("inf") else best
```

> 💡 **Quick Formula to Remember:** The number of items inside your window from `left` to `right` is always **`right - left + 1`**. (Example: from spot `2` to spot `4` is `4 - 2 + 1 = 3` items: spots 2, 3, and 4).

---

## 6. Your Practice Ladder (Easy → Hard)

### Stage 1: Cardboard Cutout (Fixed Size `k`)
1. [643. Maximum Average Subarray I](./problems/643-maximum-average-subarray-i.md) — *Exact jellybean jar warm-up*
2. [1343. Sub-arrays of Size K with Avg >= Threshold](./problems/1343-number-of-sub-arrays-of-size-k-and-average-greater-than-or-equal-to-threshold.md) — *Count good windows*
3. [1456. Max Vowels in Substring of Length K](./problems/1456-maximum-number-of-vowels-in-a-substring-of-given-length.md) — *Cardboard window on letters*
4. [1876. Substrings of Size 3 with Distinct Chars](./problems/1876-substrings-of-size-three-with-distinct-characters.md) — *Fixed window of width 3*
5. [2461. Max Sum of Distinct Subarrays With Length K](./problems/2461-maximum-sum-of-distinct-subarrays-with-length-k.md) — *Fixed window + duplicate check*
6. [567. Permutation in String](./problems/567-permutation-in-string.md) — *Fixed window matching letter scales*
7. [438. Find All Anagrams in a String](./problems/438-find-all-anagrams-in-a-string.md) — *Save every matching window start*

### Stage 2: Hungry Caterpillar — Longest & Counting
8. [121. Best Time to Buy and Sell Stock](./problems/121-best-time-to-buy-and-sell-stock.md) — *Keep lowest buy price at tail, test selling at head*
9. [3. Longest Substring Without Repeating Characters](./problems/3-longest-substring-without-repeating-characters.md) — *The classic duplicate-tummy caterpillar*
10. [904. Fruit Into Baskets](./problems/904-fruit-into-baskets.md) — *At most 2 fruit flavors in tummy*
11. [1004. Max Consecutive Ones III](./problems/1004-max-consecutive-ones-iii.md) — *At most `k` zeroes allowed inside*
12. [1493. Longest Subarray of 1s After Deleting One](./problems/1493-longest-subarray-of-1s-after-deleting-one-element.md) — *At most 1 zero inside, then drop it*
13. [713. Subarray Product Less Than K](./problems/713-subarray-product-less-than-k.md) — *Count `right - left + 1` new valid subarrays each step*

### Stage 3: Squeezing Caterpillar — Shortest (Medium → Hard Boss)
14. [209. Minimum Size Subarray Sum](./problems/209-minimum-size-subarray-sum.md) — *Squeeze while valid*
15. [76. Minimum Window Substring](./problems/76-minimum-window-substring.md) — *Hard Boss: squeeze while all required letters are inside*

---

## 7. Time & Space Explained Simply

Let's connect the official Big-O names straight back to our **Cardboard Cutout** and **Caterpillar** stories:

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
      <td><b>Head & Tail moving forward</b></td>
      <td>Even though there is a <code>while</code> inside a <code>for</code>, the caterpillar's head eats each candy <b>once</b>, and its tail passes each candy <b>at most once</b> (never walks backward!). <code>N + N = 2N</code> steps!</td>
      <td><b><code>O(N)</code> Time</b></td>
    </tr>
    <tr>
      <td><b>Cardboard window tracking just a sum</b></td>
      <td>You only keep <b>1 single number</b> in your head (<code>window_sum</code>)!</td>
      <td><b><code>O(1)</code> Space</b></td>
    </tr>
    <tr>
      <td><b>Caterpillar tracking unique flavors</b></td>
      <td>You keep a small crate/set for the <code>K</code> unique items currently inside the caterpillar's tummy.</td>
      <td><b><code>O(K)</code> Space</b></td>
    </tr>
  </tbody>
</table>