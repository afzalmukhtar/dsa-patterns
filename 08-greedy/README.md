# 08. Greedy

> **Think of it like this:** Don't stress about every possible future path—at every single step, just make the **smartest, best-looking choice RIGHT NOW** and never look back!

---

## 1. Story 1: The Cashier Making Change

Imagine you owe a kid **`41¢`** in change using US coins (`25¢, 10¢, 5¢, 1¢`).
To hand over the **FEWEST coins**, you simply **greedily grab the BIGGEST coin that fits**, over and over:

```mermaid
flowchart LR
    C0["Owe: <b>41¢</b>"] -->|"Grab 25¢"| C1["Left: <b>16¢</b>"]
    C1 -->|"Grab 10¢"| C2["Left: <b>6¢</b>"]
    C2 -->|"Grab 5¢"| C3["Left: <b>1¢</b>"]
    C3 -->|"Grab 1¢"| C4["🎉 Done! Only 4 coins!"]
```

---

## 2. Story 2: The Kangaroo on Stepping Stones (`55. Jump Game`)

Stepping stones across a river show maximum jump power: `[ 2, 3, 1, 1, 4 ]`.
Keep **ONE single number** in your head: **`farthest` = the farthest stone I can reach so far!**
* If your current stone is past `farthest` → SPLASH! Return `False`.
* Otherwise stretch `farthest = max(farthest, spot + jump_power)`!

```mermaid
flowchart LR
    S0["Stone 0 (jump 2)<br/>Farthest = 2"] --> S1["Stone 1 (jump 3)<br/>Farthest = max(2, 1+3) = <b>4!</b>"]
    S1 --> Win["🎉 Farthest (4) >= Last Stone (4)!<br/><b>YOU MADE IT!</b>"]
```

---

## 3. ICONIC PROBLEM: Best Time to Buy & Sell Stock II (`122`)

> **Compare Stock I vs. Stock II!**
> * **Stock I (`121`, Sliding Window):** You can only make **ONE** buy and **ONE** sell.
> * **Stock II (`122`, Greedy!):** You can buy and sell **AS MANY TIMES AS YOU WANT** (holding 1 share at a time)!

### The Analogy: Collect Every Single Uphill Step!
Look at prices `[ 7, 1, 5, 3, 6, 4 ]`:
* `7 -> 1`: Going **downhill**? Skip!
* `1 -> 5`: Going **uphill** (`+$4`)! Buy at `1`, sell at `5`!
* `5 -> 3`: Going **downhill**? Skip!
* `3 -> 6`: Going **uphill** (`+$3`)! Buy at `3`, sell at `6`!
* `6 -> 4`: Going **downhill**? Skip!

**Wait—what if prices go uphill TWO days in a row: `$1 -> $4 -> $9`?**
Notice that `(4 - 1) + (9 - 4) = 3 + 5 = 8`, which is the **EXACT SAME** as buying at `$1` and selling at `$9` (`9 - 1 = 8`)!
**So the Greedy rule is hilariously simple:** Whenever tomorrow is higher than today, pocket `tomorrow - today`!

```mermaid
flowchart LR
    P0["$7"] -->|"📉 Down: Skip"| P1["$1"]
    P1 -->|"📈 Up: +$4!"| P2["$5"]
    P2 -->|"📉 Down: Skip"| P3["$3"]
    P3 -->|"📈 Up: +$3!"| P4["$6"]
    P4 -->|"📉 Down: Skip"| P5["$4"]
```

Total profit = `$4 + $3 = $7`!

---

## 4. FAMOUS NAMED ALGORITHM: Kadane's Algorithm (`53. Maximum Subarray`)

> **Why is Kadane's so famous?** Computer scientist **Jay Kadane** invented a 5-line **Greedy + Dynamic Programming** masterpiece that finds the **largest sum of any side-by-side stretch** (even with negative numbers!) in **ONE single walk**! *(It lives in `16-dynamic-programming/problems/53-maximum-subarray.md`, and its heart is PURE Greedy intuition!)*

### The Analogy: The Backpacker & Bad Baggage!
Imagine you are walking along a trail picking up money bags (positive) and paying tolls (negative):
`[ -2, 1, -3, 4, -1, 2, 1, -5, 4 ]`

You carry a backpack holding your **current stretch's money (`current_sum`)**.
At every new step along the trail, you make **ONE greedy choice**:
> **"Is my old backpack HELPING me (`current_sum > 0`), or is it DEBT (`current_sum < 0`) dragging me down?"**
> * If your old backpack is **NEGATIVE (debt!)** → **DROP THE OLD BACKPACK IN THE TRASH** and start fresh right here (`current_sum = num`)!
> * If your old backpack is **POSITIVE** → Keep carrying it and add the new spot (`current_sum += num`)!

```mermaid
flowchart LR
    Ask{"Is my old backpack<br/>carrying DEBT (< 0)?"}
    Ask -->|"YES! Debt hurts me!"| Drop["🗑️ DROP OLD BACKPACK!<br/>Start fresh at num!"]
    Ask -->|"NO! Cash helps me!"| Keep["🎒 KEEP BACKPACK!<br/>current_sum += num"]
    Drop --> Best["🏆 Update best_sum!"]
    Keep --> Best
```

<details>
  <summary><b>👆 Click here to watch Kadane's Backpacker walk [-2, 1, -3, 4, -1, 2, 1, -5, 4]</b></summary>
  <br/>
  <table>
    <thead>
      <tr>
        <th>Trail Spot (<code>num</code>)</th>
        <th>Old Backpack</th>
        <th>Greedy Choice: Keep or Trash?</th>
        <th>New Backpack</th>
        <th>Best Ever</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><code>-2</code></td>
        <td>(start)</td>
        <td>Start with <code>-2</code></td>
        <td><code>-2</code></td>
        <td><code>-2</code></td>
      </tr>
      <tr>
        <td><code>1</code></td>
        <td><code>-2</code> (Debt!)</td>
        <td>🗑️ Trash <code>-2</code>! Start fresh at <code>1</code>!</td>
        <td><code>1</code></td>
        <td><code>1</code></td>
      </tr>
      <tr>
        <td><code>-3</code></td>
        <td><code>1</code> (Cash)</td>
        <td>🎒 Keep: <code>1 + (-3) = -2</code></td>
        <td><code>-2</code></td>
        <td><code>1</code></td>
      </tr>
      <tr>
        <td><code>4</code></td>
        <td><code>-2</code> (Debt!)</td>
        <td>🗑️ Trash <code>-2</code>! Start fresh at <code>4</code>!</td>
        <td><code>4</code></td>
        <td><code>4</code></td>
      </tr>
      <tr>
        <td><code>-1</code></td>
        <td><code>4</code> (Cash)</td>
        <td>🎒 Keep: <code>4 + (-1) = 3</code></td>
        <td><code>3</code></td>
        <td><code>4</code></td>
      </tr>
      <tr>
        <td><code>2</code></td>
        <td><code>3</code> (Cash)</td>
        <td>🎒 Keep: <code>3 + 2 = 5</code></td>
        <td><code>5</code></td>
        <td><code>5</code></td>
      </tr>
      <tr>
        <td><code>1</code></td>
        <td><code>5</code> (Cash)</td>
        <td>🎒 Keep: <code>5 + 1 = <b>6</b></code> (<code>[4,-1,2,1]</code>!)</td>
        <td><b><code>6</code></b></td>
        <td><b><code>6</code> 🏆</b></td>
      </tr>
      <tr>
        <td><code>-5</code></td>
        <td><code>6</code> (Cash)</td>
        <td>🎒 Keep: <code>6 + (-5) = 1</code></td>
        <td><code>1</code></td>
        <td><b><code>6</code> 🏆</b></td>
      </tr>
      <tr>
        <td><code>4</code></td>
        <td><code>1</code> (Cash)</td>
        <td>🎒 Keep: <code>1 + 4 = 5</code></td>
        <td><code>5</code></td>
        <td><b><code>6</code> 🏆</b></td>
      </tr>
    </tbody>
  </table>
</details>

---

## 5. WAIT! The #1 Danger: When Does Greedy FAIL? (The Alien Coins Trap!)

Suppose an alien planet uses weird coins: **`[ 1¢, 3¢, 4¢ ]`**, and you must make **`6¢`** with the fewest coins!

```mermaid
flowchart TD
    Start["Target: 6¢ using Alien Coins [1¢, 3¢, 4¢]"]
    Start -->|"😈 Greedy grabs BIGGEST coin (4¢) first!"| Bad["4¢ + 1¢ + 1¢<br/><b>3 coins ❌ WRONG!</b>"]
    Start -->|"🧠 Smarter choice skips 4¢!"| Good["3¢ + 3¢<br/><b>2 coins ✅ OPTIMAL!</b>"]
```

**The Golden Rule:** Before using Greedy, always try to invent a tiny counter-example like `[1, 3, 4]`! If grabbing the best-looking choice right now can trap your future self, **Greedy FAILS — switch to Dynamic Programming (DP)!**

---

## 6. Simple Python Code (Just Like the Stories)

### Pattern A: Stock II (`122. Best Time to Buy and Sell Stock II`)
```python
def max_profit_ii(prices: list[int]) -> int:
    profit = 0
    for i in range(1, len(prices)):
        if prices[i] > prices[i - 1]:          # Uphill step!
            profit += prices[i] - prices[i - 1]
    return profit
```

### Pattern B: Kadane's Algorithm (`53. Maximum Subarray`)
```python
def max_subarray(nums: list[int]) -> int:
    backpack = nums[0]
    best = nums[0]

    for num in nums[1:]:
        # Drop old debt (start fresh at num) OR keep carrying cash!
        backpack = max(num, backpack + num)
        best = max(best, backpack)

    return best
```

### Pattern C: Kangaroo Stepping Stones (`55. Jump Game`)
```python
def can_jump(nums: list[int]) -> bool:
    farthest = 0
    for spot, power in enumerate(nums):
        if spot > farthest:
            return False
        farthest = max(farthest, spot + power)
    return True
```

---

## 7. Your Practice Ladder (Easy → Hard)

1. **455. Assign Cookies** (Easy) — *Sort both; smallest working cookie to easiest kid*
2. **860. Lemonade Change** (Easy) — *Always hand out `$10` before `$5` bills*
3. **122. Best Time to Buy and Sell Stock II** (Medium) — *Pocket every single uphill jump!*
4. **53. Maximum Subarray** (Medium — in `16-dynamic-programming/problems/`) — **Kadane's Algorithm!**
5. **55. Jump Game** (Medium) — *Kangaroo stepping stones (`farthest` reach)*
6. **45. Jump Game II** (Medium) — *Minimum jumps by jumping only when current reach ends*
7. **134. Gas Station** (Medium) — *Reset start whenever tank drops below 0*
8. **135. Candy** (Hard) — *Two greedy passes: left-to-right, then right-to-left!*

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
      <td><b>Single-pass Greedy (Stock II / Kadane's / Jump Game)</b></td>
      <td>Walk across all <code>N</code> spots once, never walking backward!</td>
      <td><b><code>O(N)</code> Time</b></td>
    </tr>
    <tr>
      <td><b>Sorting-first Greedy (Assign Cookies / Activity Selection)</b></td>
      <td>Sort first so the best choice is right in front of you.</td>
      <td><b><code>O(N log N)</code> Time</b></td>
    </tr>
    <tr>
      <td><b>Extra memory used</b></td>
      <td>Just 1 or 2 tracking numbers (<code>backpack</code>, <code>farthest</code>, <code>profit</code>)!</td>
      <td><b><code>O(1)</code> Space</b></td>
    </tr>
  </tbody>
</table>