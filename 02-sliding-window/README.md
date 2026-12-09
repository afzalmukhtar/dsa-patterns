# 02. Sliding Window

> **Think of it like this:** Never recount the whole group from scratch! Slide a **cardboard cutout window** 1 step to the right—just **ADD the 1 new item entering on the right** and **SUBTRACT the 1 old item leaving on the left**!

---

## 1. Story 1: The Cardboard Candy Frame (Fixed-Size Window)

Imagine 6 bowls of candy lined up on a table: `[ 2, 1, 5, 1, 3, 2 ]`.
You are allowed to pick **any 3 bowls sitting right next to each other** (`k = 3`), and you want the **most candy**!

### The Slow Way (Recounting Everything!)
* Count bowls `0, 1, 2`: `2 + 1 + 5 = 8`.
* Now slide over and recount `1, 2, 3` from scratch: `1 + 5 + 1 = 7`.
* Hey! You just recounted `1 + 5` ALL OVER AGAIN! Imagine if the window was 10,000 bowls wide—recounting 9,999 overlapping bowls every step would take forever!

### The Smart Way (The Sliding Cardboard Frame!)
Cut a hole of size `3` in a piece of cardboard and lay it over the first 3 bowls: `[ 2, 1, 5 ]` → **Total = `8`**.

Now slide the cardboard frame **1 inch to the right**:
* Which bowl **fell out** on the left? **`2`** → Subtract `2`!
* Which bowl **stepped in** on the right? **`1`** → Add `1`!
* New total = `8 - 2 + 1 = 7`! **Only TWO tiny operations**, even if the window holds 1,000,000 bowls!

```mermaid
flowchart LR
    W1["Frame 1:<br/><b>[ 2, 1, 5 ]</b> , 1 , 3 , 2<br/>Sum = <b>8</b>"] -->|"Slide 1 step right:<br/>➖ Drop 2 (left)<br/>➕ Add 1 (right)"| W2["Frame 2:<br/>2 , <b>[ 1, 5, 1 ]</b> , 3 , 2<br/>Sum = 8 - 2 + 1 = <b>7</b>"]
    W2 -->|"Slide 1 step right:<br/>➖ Drop 1 (left)<br/>➕ Add 3 (right)"| W3["Frame 3:<br/>2 , 1 , <b>[ 5, 1, 3 ]</b> , 2<br/>Sum = 7 - 1 + 3 = <b>9 🏆</b>"]
```

---

## 2. Story 2: The Hungry Caterpillar (Variable-Size Window)

What if the problem does **NOT** tell you the window size `k`? Instead, it asks for the **LONGEST** or **SHORTEST** valid stretch (like *"longest word piece with NO duplicate letters"*)!

Picture a **Hungry Caterpillar** crawling from left to right across the letters:
1. **Eat (`right` stretches forward):** The caterpillar's head chomps the next letter on the right.
2. **Tummy Ache? (`while` rule is broken):** Uh oh! It ate a duplicate letter (or ate too much sum)!
3. **Shrink (`left` pulls forward):** It pulls its tail forward—spitting out letters from the left—**until its tummy feels fine again!**
4. **Measure:** Record the caterpillar's length (`right - left + 1`) and keep crawling!

```mermaid
flowchart LR
    Eat["🐛 1. EXPAND HEAD<br/>right += 1<br/>(Eat next item)"] --> Check{"🤕 Tummy ache?<br/>(Rule broken?)"}
    Check -->|"YES! Shrink tail!"| Shrink["🐛 2. SHRINK TAIL<br/>left += 1<br/>(Drop left item until OK)"]
    Shrink --> Check
    Check -->|"NO! Healthy!"| Save["📏 3. UPDATE BEST<br/>Record window length!"]
    Save --> Eat
```

---

## 3. ICONIC PROBLEM: Best Time to Buy & Sell Stock (`121`)

> **The Analogy: The Time-Traveler's Lemonade Stand!**
> You have a time machine showing daily stock prices: `[ 7, 1, 5, 3, 6, 4 ]`.
> You may **buy ONCE** on an earlier day (`buy`) and **sell ONCE** on a later day (`sell`). Maximize your profit!

Watch how this is literally a **2-pointer sliding window**:
* **`buy` (Left hand):** The **CHEAPEST price** you have seen so far.
* **`sell` (Right hand):** Today's price (walking day by day from left to right).

At every new day (`sell`), ask ONE question:
1. **Is today CHEAPER than my current `buy` price?**
   * If **YES** (e.g., price dropped from `$7` to `$1`) → Why on earth would you ever buy at `$7` when you can buy at `$1`?! **Teleport `buy` directly to today (`buy = sell`)!**
2. **Otherwise (today is higher than `buy`):**
   * Check your profit (`price[sell] - price[buy]`) and remember the biggest profit!

```mermaid
flowchart LR
    D0["Day 0: $7<br/>Buy=$7"] -->|"Drops to $1!<br/>Teleport Buy here!"| D1["Day 1: <b>$1 (Buy!)</b>"]
    D1 --> D2["Day 2: $5<br/>Profit = $4"]
    D2 --> D3["Day 3: $3<br/>Profit = $2"]
    D3 --> D4["Day 4: <b>$6 (Sell!)</b><br/>Profit = <b>$5 🏆</b>"]
    D4 --> D5["Day 5: $4<br/>Profit = $3"]
```

<details>
  <summary><b>👆 Click here to trace Stock Prices [7, 1, 5, 3, 6, 4] day by day</b></summary>
  <br/>
  <table>
    <thead>
      <tr>
        <th>Day (<code>sell</code>)</th>
        <th>Today's Price</th>
        <th>Cheapest Buy Seen (<code>buy</code>)</th>
        <th>Action</th>
        <th>Best Profit So Far</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b>Day 0</b></td>
        <td><code>$7</code></td>
        <td><code>$7</code></td>
        <td>Start here</td>
        <td><code>$0</code></td>
      </tr>
      <tr>
        <td><b>Day 1</b></td>
        <td><code>$1</code></td>
        <td><b><code>$1</code></b></td>
        <td>Cheaper than $7! Move <code>buy</code> to Day 1!</td>
        <td><code>$0</code></td>
      </tr>
      <tr>
        <td><b>Day 2</b></td>
        <td><code>$5</code></td>
        <td><code>$1</code></td>
        <td>Profit = <code>5 - 1 = $4</code></td>
        <td><code>$4</code></td>
      </tr>
      <tr>
        <td><b>Day 3</b></td>
        <td><code>$3</code></td>
        <td><code>$1</code></td>
        <td>Profit = <code>3 - 1 = $2</code></td>
        <td><code>$4</code></td>
      </tr>
      <tr>
        <td><b>Day 4</b></td>
        <td><code>$6</code></td>
        <td><code>$1</code></td>
        <td>Profit = <code>6 - 1 = <b>$5</b></code></td>
        <td><b><code>$5</code> 🏆</b></td>
      </tr>
      <tr>
        <td><b>Day 5</b></td>
        <td><code>$4</code></td>
        <td><code>$1</code></td>
        <td>Profit = <code>4 - 1 = $3</code></td>
        <td><b><code>$5</code> 🏆</b></td>
      </tr>
    </tbody>
  </table>
  <p><b>Note:</b> Compare this with <b>Stock II (<code>122</code>)</b> in the <b>Greedy README</b> — in Stock I you can only make 1 trade; in Stock II you can buy &amp; sell as many times as you want!</p>
</details>

---

## 4. Let's Trace Two More Classics Together (Interactive!)

### Problem 1 (Medium Classic): Longest Substring Without Repeating Characters (`3`)
**Question:** Find the longest stretch of unique letters in `"abca"`.

<details>
  <summary><b>👆 Click here to watch the Hungry Caterpillar crawl across "abca"</b></summary>
  <br/>
  <table>
    <thead>
      <tr>
        <th>Step</th>
        <th>Head Eats (<code>right</code>)</th>
        <th>Tummy Ache? (Duplicate?)</th>
        <th>Caterpillar Window</th>
        <th>Best Length</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b>1</b></td>
        <td><code>'a'</code></td>
        <td>No</td>
        <td><code>[ a ]</code></td>
        <td><code>1</code></td>
      </tr>
      <tr>
        <td><b>2</b></td>
        <td><code>'b'</code></td>
        <td>No</td>
        <td><code>[ a, b ]</code></td>
        <td><code>2</code></td>
      </tr>
      <tr>
        <td><b>3</b></td>
        <td><code>'c'</code></td>
        <td>No</td>
        <td><code>[ a, b, c ]</code></td>
        <td><b><code>3</code> 🏆</b></td>
      </tr>
      <tr>
        <td><b>4</b></td>
        <td><code>'a'</code></td>
        <td>🤕 <b>YES!</b> Duplicate <code>'a'</code>! Spit out left <code>'a'</code> (<code>left = 1</code>)</td>
        <td><code>[ b, c, a ]</code></td>
        <td><b><code>3</code> 🏆</b></td>
      </tr>
    </tbody>
  </table>
</details>

---

### Problem 2 (Medium): Minimum Size Subarray Sum (`209`)
**Question:** Find the **SHORTEST** subarray of positive numbers `[2, 3, 1, 2, 4, 3]` whose sum is at least `7`.

**Caterpillar Flip!** For *longest*, we shrink when **broken**. For *shortest*, we shrink as much as possible while **VALID (`window_sum >= 7`)**, recording the length *inside* the shrink loop!

<details>
  <summary><b>👆 Click here to watch the Shortest-Window Caterpillar</b></summary>
  <br/>
  <table>
    <thead>
      <tr>
        <th>Head Eats</th>
        <th>Window Before Shrink</th>
        <th>Sum &gt;= 7?</th>
        <th>Shrink Tail While Valid!</th>
        <th>Shortest Found</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><code>2, 3, 1, 2</code></td>
        <td><code>[2, 3, 1, 2]</code> (sum 8)</td>
        <td>✅ YES!</td>
        <td>Record len <code>4</code> → drop <code>2</code> → <code>[3, 1, 2]</code> (sum 6, stop)</td>
        <td><code>4</code></td>
      </tr>
      <tr>
        <td><code>4</code></td>
        <td><code>[3, 1, 2, 4]</code> (sum 10)</td>
        <td>✅ YES!</td>
        <td>Len <code>4</code> → drop <code>3</code> (sum 7, len <code>3</code>) → drop <code>1</code> (sum 6, stop)</td>
        <td><code>3</code></td>
      </tr>
      <tr>
        <td><code>3</code></td>
        <td><code>[2, 4, 3]</code> (sum 9)</td>
        <td>✅ YES!</td>
        <td>Len <code>3</code> → drop <code>2</code> → <b><code>[4, 3]</code> (sum 7, len <code>2</code>!)</b> → drop <code>4</code></td>
        <td><b><code>2</code> 🏆</b></td>
      </tr>
    </tbody>
  </table>
</details>

---

## 5. WAIT! When Does Sliding Window FAIL? (The Negative Number Trap!)

**READ THIS TWICE!** The Hungry Caterpillar ONLY works if:
* Stretching right makes the window **BIGGER/WORSE**, and
* Shrinking left makes the window **SMALLER/BETTER**!

Now imagine the array has **NEGATIVE numbers**: `[ 2, -5, 10 ]` and you want sum `>= 7`.
When the caterpillar shrinks its tail and drops **`-5`**, the sum actually goes **UP** instead of down! The caterpillar has NO idea whether to grow or shrink!

```mermaid
flowchart TD
    Q1{"Are you looking for a CONTIGUOUS<br/>subarray or substring?"}
    Q1 -->|"NO"| NoSW1["❌ Not Sliding Window!<br/>(Try HashMap, Sorting, or DP)"]
    Q1 -->|"YES"| Q2{"Are you summing numbers that include<br/>NEGATIVE numbers?"}
    Q2 -->|"YES (Negatives present!)"| NoSW2["🛑 SLIDING WINDOW BREAKS!<br/>Use <b>Prefix Sum + HashMap</b> instead!"]
    Q2 -->|"NO (All positives / char counts / fixed size k)"| YesSW["✅ USE SLIDING WINDOW!<br/>Cardboard Frame (fixed) or Caterpillar (variable)!"]
```

---

## 6. Simple Python Code (Just Like the Stories)

### Pattern A: Cardboard Candy Frame (Fixed Window of Size `k`)
```python
def max_sum_size_k(nums: list[int], k: int) -> int:
    window_sum = sum(nums[:k])     # Fill first frame
    best = window_sum

    for right in range(k, len(nums)):
        window_sum += nums[right]      # +1 candy entering right
        window_sum -= nums[right - k]  # -1 candy leaving left
        best = max(best, window_sum)

    return best
```

### Pattern B: Hungry Caterpillar (`3. Longest Substring Without Repeating Characters`)
```python
def length_of_longest_substring(s: str) -> int:
    in_tummy = set()
    left = 0
    best = 0

    for right in range(len(s)):
        while s[right] in in_tummy:     # Tummy ache! Duplicate!
            in_tummy.remove(s[left])    # Spit out tail letter
            left += 1
        in_tummy.add(s[right])          # Eat new letter
        best = max(best, right - left + 1)

    return best
```

### Pattern C: Time-Traveler's Lemonade Stand (`121. Best Time to Buy and Sell Stock`)
```python
def max_profit(prices: list[int]) -> int:
    buy = 0
    best_profit = 0

    for sell in range(1, len(prices)):
        if prices[sell] < prices[buy]:
            buy = sell                  # Found a cheaper day -> teleport buy here!
        else:
            best_profit = max(best_profit, prices[sell] - prices[buy])

    return best_profit
```

---

## 7. Your Practice Ladder (Easy → Hard)

### Stage 1: Fixed-Size Cardboard Frame (Easy → Medium)
1. [643. Maximum Average Subarray I](./problems/643-maximum-average-subarray-i.md) — *Purest cardboard frame*
2. [1876. Substrings of Size Three with Distinct Characters](./problems/1876-substrings-of-size-three-with-distinct-characters.md) — *Tiny frame of size 3*
3. [1343. Number of Sub-arrays of Size K and Avg >= Threshold](./problems/1343-number-of-sub-arrays-of-size-k-and-average-greater-than-or-equal-to-threshold.md) — *Count valid frames*
4. [1456. Maximum Number of Vowels in Substring of Length K](./problems/1456-maximum-number-of-vowels-in-a-substring-of-given-length.md) — *+1 vowel in, -1 vowel out*
5. [2461. Maximum Sum of Distinct Subarrays With Length K](./problems/2461-maximum-sum-of-distinct-subarrays-with-length-k.md) — *Frame + HashMap scales*
6. [567. Permutation in String](./problems/567-permutation-in-string.md) — *Does frame's letter count match `s1`?*
7. [438. Find All Anagrams in a String](./problems/438-find-all-anagrams-in-a-string.md) — *Collect every matching frame start*

### Stage 2: Variable-Size Caterpillar & Stock (Easy → Medium)
8. [121. Best Time to Buy and Sell Stock](./problems/121-best-time-to-buy-and-sell-stock.md) — *Time-Traveler's Lemonade Stand!*
9. [3. Longest Substring Without Repeating Characters](./problems/3-longest-substring-without-repeating-characters.md) — *Classic Hungry Caterpillar*
10. [904. Fruit Into Baskets](./problems/904-fruit-into-baskets.md) — *At most 2 fruit types in tummy*
11. [1004. Max Consecutive Ones III](./problems/1004-max-consecutive-ones-iii.md) — *Allowed up to `k` zeroes in tummy*
12. [1493. Longest Subarray of 1's After Deleting One Element](./problems/1493-longest-subarray-of-1s-after-deleting-one-element.md) — *Same as `1004` with `k = 1`!*
13. [209. Minimum Size Subarray Sum](./problems/209-minimum-size-subarray-sum.md) — *Shortest valid caterpillar*
14. [713. Subarray Product Less Than K](./problems/713-subarray-product-less-than-k.md) — *Every valid window adds `right - left + 1` subarrays*

### Stage 3: Hard Boss
15. [76. Minimum Window Substring](./problems/76-minimum-window-substring.md) — *Shrink while holding all required letters!*

---

## 8. Time & Space Explained Simply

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
      <td><b>Why is a <code>while</code> inside a <code>for</code> NOT slow?!</b></td>
      <td>The caterpillar's head (<code>right</code>) touches each item ONCE, and its tail (<code>left</code>) also passes each item AT MOST ONCE! Total steps = at most <code>2N</code>!</td>
      <td><b><code>O(N)</code> Time</b></td>
    </tr>
    <tr>
      <td><b>Cardboard frame / Stock</b></td>
      <td>You only remember a couple of numbers (<code>window_sum</code>, <code>buy</code>).</td>
      <td><b><code>O(1)</code> Space</b></td>
    </tr>
    <tr>
      <td><b>Caterpillar with letter counts</b></td>
      <td>You store up to <code>K</code> unique letters inside your HashMap/Set (at most 26 for lowercase English letters!).</td>
      <td><b><code>O(K)</code> Space</b></td>
    </tr>
  </tbody>
</table>