# 16. Dynamic Programming (DP)

> **Think of it like this:** Dynamic Programming sounds scary, but it is literally just **ONE tiny superpower**: **"NEVER solve the exact same math problem twice — write the answer on a sticky note and reuse it!"**

---

## 1. Story 1: The Lazy Genius & The Sticky-Note Wall (`70. Climbing Stairs`)

Imagine I ask you: **"What is `1 + 1 + 1 + 1 + 1`?"**
You count on your fingers and say **`5`**.
Now I write one more **`+ 1`** at the end: **"What is `1 + 1 + 1 + 1 + 1 + 1`?"**
Did you recount all six `1`s from scratch? **NO!** You instantly yelled **`6`** because you remembered the previous answer was **`5`**!

**CONGRATULATIONS! YOU JUST DID DYNAMIC PROGRAMMING!**

### Climbing Stairs (`70`) — How Many Ways to Reach Step `N`?
You can jump **1 step** OR **2 steps** at a time. How many ways can you land on **Step 5**?
Think backward for 1 second: Where could your very last jump have come from?
* Either you stood on **Step 4** and jumped `+1`, OR
* You stood on **Step 3** and jumped `+2`!

$$\text{ways}(5) = \text{ways}(4) + \text{ways}(3)$$

```mermaid
flowchart LR
    S1["Step 1<br/><b>1 way</b>"] --> S3["Step 3<br/>1 + 2 = <b>3 ways</b>"]
    S2["Step 2<br/><b>2 ways</b>"] --> S3
    S2 --> S4["Step 4<br/>2 + 3 = <b>5 ways</b>"]
    S3 --> S4
    S3 --> S5["Step 5<br/>3 + 5 = <b>8 ways! 🎉</b>"]
    S4 --> S5
```

### The 2 Ways to Write ANY DP Solution (Same Brain, Different Direction!)
1. **Top-Down (Memoization = Recursion + Sticky Note Cache):** Start at `Step 5`, ask helpers for `Step 4` and `Step 3`, and stick every answer into a dictionary `memo = {}` so you NEVER recompute the same step!
2. **Bottom-Up (Tabulation = Fill a Table Left-to-Right):** Start at `Step 1` and `Step 2`, and fill up an array `dp[3]`, `dp[4]`, `dp[5]` in a clean `for` loop! *(Even better: since Step `i` only looks at `i-1` and `i-2`, you only need TWO variables — `O(1)` space!)*

---

## 2. Story 2: The "Rob or Skip" Dilemma (`198. House Robber` — 1D DP)

Houses on a street hold cash: `[ $2, $7, $9, $3, $1 ]`.
**Rule:** If you rob two neighboring houses, the alarm goes off! What is the **MAXIMUM cash** you can steal?

Stand in front of House `i` and compare **TWO simple choices**:
1. **ROB this house:** Take `cash[i]` + the best stash you had **2 houses ago (`dp[i - 2]`)**!
2. **SKIP this house:** Keep whatever best stash you already had at the **previous house (`dp[i - 1]`)**!

$$\text{dp}[i] = \max(\text{dp}[i - 1], \ \text{cash}[i] + \text{dp}[i - 2])$$

<details>
  <summary><b>👆 Click here to fill the Sticky-Note Table for Houses [2, 7, 9, 3, 1]</b></summary>
  <br/>
  <table>
    <thead>
      <tr>
        <th>House <code>i</code> (Cash)</th>
        <th>Option A: Skip (<code>dp[i-1]</code>)</th>
        <th>Option B: Rob (<code>cash + dp[i-2]</code>)</th>
        <th>Winner Sticky Note (<code>dp[i]</code>)</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b>0</b> (<code>$2</code>)</td>
        <td>—</td>
        <td><code>$2</code></td>
        <td><b><code>$2</code></b></td>
      </tr>
      <tr>
        <td><b>1</b> (<code>$7</code>)</td>
        <td><code>$2</code></td>
        <td><code>$7</code></td>
        <td><b><code>$7</code></b></td>
      </tr>
      <tr>
        <td><b>2</b> (<code>$9</code>)</td>
        <td><code>$7</code></td>
        <td><code>$9 + $2 = <b>$11</b></code></td>
        <td><b><code>$11</code></b></td>
      </tr>
      <tr>
        <td><b>3</b> (<code>$3</code>)</td>
        <td><code>$11</code></td>
        <td><code>$3 + $7 = $10</code></td>
        <td><b><code>$11</code></b> (Better to skip $3!)</td>
      </tr>
      <tr>
        <td><b>4</b> (<code>$1</code>)</td>
        <td><code>$11</code></td>
        <td><code>$1 + $11 = <b>$12</b></code></td>
        <td><b><code>$12</code> 🏆</b> (Robbed 2 + 9 + 1!)</td>
      </tr>
    </tbody>
  </table>
</details>

---

## 3. Story 3: Revenge on the Alien Coins Trap! (`322. Coin Change`)

Remember the **Alien Coins `[ 1¢, 3¢, 4¢ ]`** for target **`6¢`** that **BROKE Greedy** in `08-greedy/README.md`? (Greedy picked `4 + 1 + 1 = 3` coins instead of `3 + 3 = 2` coins!)

**Watch DP crush it effortlessly!**
Fill a table from `0¢` up to `6¢` where `dp[amt]` = **"Fewest coins to make `amt`!"**
For EVERY amount, simply try ALL 3 coins (`1¢`, `3¢`, `4¢`) and pick the **cheapest** past sticky note + `1` coin!

```mermaid
flowchart LR
    A0["0¢: <b>0 coins</b>"] --> A1["1¢: <b>1</b>"]
    A1 --> A2["2¢: <b>2</b>"]
    A0 -->|"use 3¢"| A3["3¢: <b>1</b>"]
    A0 -->|"use 4¢"| A4["4¢: <b>1</b>"]
    A3 -->|"3¢ + 3¢!"| A6["6¢: min(dp[5]+1, <b>dp[3]+1</b>, dp[2]+1)<br/>= <b>2 coins! 🏆</b>"]
```

---

## 4. Story 4: The 2D Grid & The 2-Word Detective (2D DP!)

When your answer depends on **TWO changing things** (like `(row, col)`, or `(index in word1, index in word2)`, or `(item, remaining backpack weight)`), just upgrade your sticky-note row into a **2D Checkerboard Grid**!

### Example A: Robot in a Maze (`62. Unique Paths`)
A robot can only walk **RIGHT** or **DOWN**. How many ways can it reach square `(r, c)`?
* Only from the square **ABOVE (`dp[r-1][c]`)** or the square to the **LEFT (`dp[r][c-1]`)**!
* So every square is simply: **`dp[r][c] = top + left`**!

### Example B: Longest Common Subsequence (`1143. LCS`)
Compare two words like `"ace"` and `"abcde"` letter by letter:
* **Letters MATCH (`'a' == 'a'`):** Yay! `+1` point + diagonal answer (`1 + dp[i-1][j-1]`)!
* **Letters DON'T match:** Skip 1 letter from word1 OR skip 1 letter from word2 — keep whichever is bigger (`max(top, left)`)!

### Bonus Spotlight: Kadane's Algorithm (`53. Maximum Subarray` — In Your Repo!)
Remember **Kadane's Algorithm** from `08-greedy/README.md`? It is ALSO the cleanest **1D DP** in history!
* **State:** `dp[i]` = best subarray sum **ending right at spot `i`**.
* **Transition:** Either start fresh at `nums[i]`, or extend the previous best `dp[i-1] + nums[i]`!
  $$\text{dp}[i] = \max(\text{nums}[i], \ \text{dp}[i - 1] + \text{nums}[i])$$

---

## 5. The 4-Step Recipe to Crack ANY DP Problem!

Whenever you see **"minimum / maximum cost"**, **"count total ways"**, or **"can we reach target?"** (and Greedy fails!), fill out these 4 blanks BEFORE writing code:

1. **What does `dp[i]` mean in plain English?** *(e.g., "fewest coins to make amount `i`")*
2. **Base Case (What do I know for free?):** *(e.g., `dp[0] = 0` — zero coins to make `0¢`!)*
3. **Transition (What choices lead into `i`?):** *(e.g., `dp[i] = min(dp[i - coin] + 1)`)*
4. **Where is the Final Answer?** *(e.g., `dp[amount]`, or `max(dp)` for Kadane's/LIS!)*

---

## 6. WAIT! When Do You NOT Need DP? (Constraint Lock-In)

```mermaid
flowchart TD
    Q1{"Does the problem ask to LIST EVERY SINGLE solution<br/>(all paths, all subsets, all permutations)?"}
    Q1 -->|"YES"| UseBT["🛑 DP only counts/optimizes — it doesn't list all combos!<br/>Use <b>Backtracking</b> instead!"]
    Q1 -->|"NO (Only need a single MIN / MAX / COUNT / YES-NO)"| Q2{"Does grabbing the best local choice ALWAYS work<br/>(no counter-example like Alien Coins [1,3,4])?"}
    Q2 -->|"YES"| UseGr["⚡ Use <b>Greedy</b>! Faster and uses O(1) space!"]
    Q2 -->|"NO (Local choice can trap your future self!)"| UseDP["✅ USE DYNAMIC PROGRAMMING!<br/>Write the 4-Step Recipe!"]
```

---

## 7. Simple Python Code (Just Like the Stories)

### Pattern A: Climbing Stairs (`70` — `O(1)` Space Bottom-Up!)
```python
def climb_stairs(n: int) -> int:
    if n <= 2:
        return n
    two_back, one_back = 1, 2
    for _ in range(3, n + 1):
        curr = one_back + two_back
        two_back, one_back = one_back, curr
    return one_back
```

### Pattern B: House Robber (`198` — Rob or Skip!)
```python
def rob(nums: list[int]) -> int:
    two_back = 0
    one_back = 0
    for cash in nums:
        best_here = max(one_back, cash + two_back)  # Skip vs. Rob!
        two_back, one_back = one_back, best_here
    return one_back
```

### Pattern C: Alien Coins Redemption (`322. Coin Change`)
```python
def coin_change(coins: list[int], amount: int) -> int:
    # Fill sticky notes with "impossible" (amount + 1)
    dp = [amount + 1] * (amount + 1)
    dp[0] = 0  # Base case: 0 coins to make 0 cents!

    for amt in range(1, amount + 1):
        for coin in coins:
            if coin <= amt:
                dp[amt] = min(dp[amt], dp[amt - coin] + 1)

    return dp[amount] if dp[amount] <= amount else -1
```

### Pattern D: 2D Grid Checkerboard (`1143. Longest Common Subsequence`)
```python
def longest_common_subsequence(text1: str, text2: str) -> int:
    m, n = len(text1), len(text2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]

    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if text1[i - 1] == text2[j - 1]:
                dp[i][j] = 1 + dp[i - 1][j - 1]             # Letters MATCH!
            else:
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])  # Skip 1 letter!

    return dp[m][n]
```

---

## 8. Your Practice Ladder (Easy → Hard)

### Stage 1: 1D Sticky-Note Row (Easy → Medium)
1. **70. Climbing Stairs** (Easy) — *Purest Fibonacci DP*
2. [53. Maximum Subarray](./problems/53-maximum-subarray.md) — **Kadane's Algorithm!** *(In your repo!)*
3. **198. House Robber** (Medium) — *Rob or Skip*
4. **322. Coin Change** (Medium) — *Unbounded Knapsack: beat the Alien Coins!*
5. **300. Longest Increasing Subsequence (LIS)** (Medium) — *Look back at every smaller number*
6. **139. Word Break** (Medium) — *Can prefix `dp[j]` + dictionary slice `s[j:i]` reach `i`?*

### Stage 2: 2D Checkerboard Grid (Medium → Hard)
7. **62. Unique Paths** (Medium) — *`top + left` robot grid*
8. **416. Partition Equal Subset Sum** (Medium) — *Classic 0/1 Knapsack ("can a subset hit `total // 2`?")*
9. **1143. Longest Common Subsequence** (Medium) — *Two-string checkerboard*
10. **72. Edit Distance** (Medium/Hard) — *Insert / Delete / Replace on 2D checkerboard*

---

## 9. Time & Space Explained Simply

**The Universal DP Big-O Formula:**
$$\text{Total Time} = (\text{Number of Sticky Notes}) \times (\text{Work per Sticky Note})$$

<table>
  <thead>
    <tr>
      <th>Problem</th>
      <th>Sticky Notes Built</th>
      <th>Work per Note</th>
      <th>Big-O Time</th>
      <th>Big-O Space</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>Climbing Stairs / House Robber / Kadane's</b></td>
      <td><code>N</code> notes</td>
      <td>Check 2 past notes (<code>O(1)</code>)</td>
      <td><code>O(N)</code></td>
      <td><code>O(1)</code> optimized!</td>
    </tr>
    <tr>
      <td><b>Coin Change (<code>322</code>)</b></td>
      <td><code>A</code> notes (<code>0..amount</code>)</td>
      <td>Try all <code>C</code> coins</td>
      <td><code>O(A * C)</code></td>
      <td><code>O(A)</code></td>
    </tr>
    <tr>
      <td><b>2D Grid / LCS (<code>62</code>, <code>1143</code>)</b></td>
      <td><code>M * N</code> grid cells</td>
      <td>Check top/left/diag (<code>O(1)</code>)</td>
      <td><code>O(M * N)</code></td>
      <td><code>O(M * N)</code> (or <code>O(N)</code> with 1-row trick!)</td>
    </tr>
  </tbody>
</table>