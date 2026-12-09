# 10. Greedy

> **Think of it like this:** Don't stress about every possible future path—at every single step, just make the **smartest, best-looking choice RIGHT NOW** and never look back!

---

## 1. Story 1: The Cashier Making Change

Imagine you work at a candy store and owe a kid **`41¢`** in change. Your cash register has standard US coins: **Quarters (`25¢`), Dimes (`10¢`), Nickels (`5¢`), Pennies (`1¢`)**.

You want to hand over the **FEWEST coins possible**. What does your brain automatically do?

You don't draw a giant math tree! You just **greedily grab the BIGGEST coin that still fits**, over and over:

```mermaid
flowchart LR
    C0["Owe: <b>41¢</b>"] -->|"Grab biggest coin: 25¢"| C1["Left: <b>16¢</b>"]
    C1 -->|"Grab biggest coin: 10¢"| C2["Left: <b>6¢</b>"]
    C2 -->|"Grab biggest coin: 5¢"| C3["Left: <b>1¢</b>"]
    C3 -->|"Grab biggest coin: 1¢"| C4["🎉 Done! <b>0¢ left</b><br/>Only 4 coins used!"]
```

**That is a Greedy Algorithm!**
* Pick the best choice available *right now*.
* Lock it in permanently (never undo or backtrack!).
* Repeat until done!

---

## 2. Story 2: The Kangaroo on Stepping Stones (`55. Jump Game`)

Imagine a kangaroo crossing a river on stepping stones: `[ 2,  3,  1,  1,  4 ]`.
Each stone has a number painted on it showing the **maximum jump length** from that stone.
Question: **Can the kangaroo reach the last stone?**

### The Slow Way
Try jumping 1 step from stone 0... or 2 steps... then from there try 1, 2, or 3 steps... way too many branching paths!

### The Greedy Way ("Farthest Reachable Stone"!)
Instead of tracking *every* path, just keep **ONE single number** in your head:
> **"What is the FARTHEST stone I could possibly reach so far?"**

As you walk stone by stone from left to right:
1. If you reach a stone **past your farthest reach**, you fell into the river! Return **`False`**!
2. Otherwise, greedily stretch your farthest reach: `farthest = max(farthest, spot + jump_power)`!
3. If `farthest` reaches or passes the final stone, you made it! Return **`True`**!

```mermaid
flowchart LR
    S0["Stone 0 (jump 2)<br/>Farthest = 2"] --> S1["Stone 1 (jump 3)<br/>Farthest = max(2, 1+3) = <b>4!</b>"]
    S1 --> Win["🎉 Farthest (4) >= Last Stone (4)!<br/><b>YOU MADE IT!</b>"]
```

---

## 3. Let's Solve 3 Real Problems Together (Interactive!)

### Problem 1 (Easy): Assign Cookies (`455`)
**Question:** You have hungry kids with greed levels `[1, 2, 3]` and cookies of sizes `[1, 1]`. Each kid needs a cookie `>=` their greed level. Maximize happy kids!

**Greedy Strategy:** Give the **smallest cookie that works** to the **easiest-to-please kid**! Don't waste a giant cookie on a kid who only wanted a tiny crumb!

<details>
  <summary><b>👆 Click here to hand out cookies greedily</b></summary>
  <br/>
  <p><b>Sort both lists first!</b> Kids: <code>[1, 2, 3]</code> | Cookies: <code>[1, 1]</code></p>
  <table>
    <thead>
      <tr>
        <th>Cookie Size</th>
        <th>Hungriest Unfed Kid (Smallest First)</th>
        <th>Big Enough?</th>
        <th>Result</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><code>1</code></td>
        <td>Kid needing <code>1</code></td>
        <td><code>1 &gt;= 1</code> ✅ YES!</td>
        <td>Happy kid #1! Move to next kid &amp; next cookie.</td>
      </tr>
      <tr>
        <td><code>1</code></td>
        <td>Kid needing <code>2</code></td>
        <td><code>1 &gt;= 2</code> ❌ Too small!</td>
        <td>Toss cookie aside (no remaining kid wants size 1 either!).</td>
      </tr>
    </tbody>
  </table>
  <p><b>Total Happy Kids: <code>1</code> 🏆</b></p>
</details>

---

### Problem 2 (Medium): Jump Game Failure Case (`[3, 2, 1, 0, 4]`)
**Question:** Can the kangaroo reach the last stone (index 4) on `[3, 2, 1, 0, 4]`?

<details>
  <summary><b>👆 Click here to watch the kangaroo get stuck at the zero stone</b></summary>
  <br/>
  <table>
    <thead>
      <tr>
        <th>Standing on Spot</th>
        <th>Can I Even Reach This Spot?</th>
        <th>Jump Power</th>
        <th>New <code>farthest</code> (<code>max(farthest, spot + power)</code>)</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><code>0</code></td>
        <td><code>0 &lt;= 0</code> ✅</td>
        <td><code>3</code></td>
        <td><code>max(0, 0 + 3) = 3</code></td>
      </tr>
      <tr>
        <td><code>1</code></td>
        <td><code>1 &lt;= 3</code> ✅</td>
        <td><code>2</code></td>
        <td><code>max(3, 1 + 2) = 3</code></td>
      </tr>
      <tr>
        <td><code>2</code></td>
        <td><code>2 &lt;= 3</code> ✅</td>
        <td><code>1</code></td>
        <td><code>max(3, 2 + 1) = 3</code></td>
      </tr>
      <tr>
        <td><code>3</code></td>
        <td><code>3 &lt;= 3</code> ✅</td>
        <td><code>0</code></td>
        <td><code>max(3, 3 + 0) = 3</code></td>
      </tr>
      <tr>
        <td><code>4</code></td>
        <td><code>4 &lt;= 3</code> ❌ <b>SPLASH!</b></td>
        <td>—</td>
        <td><b>Return <code>False</code>!</b> Stuck at stone 3!</td>
      </tr>
    </tbody>
  </table>
</details>

---

### Problem 3 (Medium): Gas Station Circle (`134`)
**Question:** You have a circular road with gas stations. At each station you gain `gas[i]` and spend `cost[i]` to reach the next station. Find the starting station that lets you complete the full loop!

**Two Super-Simple Greedy Facts:**
1. If `total_gas < total_cost`, it is **impossible** from ANY station (you simply don't have enough fuel for the circle!). Return `-1`.
2. Otherwise, a solution **definitely exists**! Walk from station `0`: whenever your tank drops **below `0`**, NONE of the stations you just tried could be the start — so greedily **reset your starting station to `i + 1`** and refill tank to `0`!

---

## 4. WAIT! The #1 Danger: When Does Greedy FAIL? (The Alien Coins Trap!)

**READ THIS TWICE!** Greedy feels so easy that beginners try to use it everywhere—and get burned!

### The Alien Planet Coins Story
Suppose you visit an alien planet with weird coins: **`[ 1¢,  3¢,  4¢ ]`**.
You need to make **`6¢`** using the **fewest coins possible**.

```mermaid
flowchart TD
    Start["Target: 6¢ using Alien Coins [1¢, 3¢, 4¢]"]
    Start -->|"😈 Greedy grabs BIGGEST coin (4¢) first!"| Bad["4¢ + 1¢ + 1¢<br/><b>3 coins ❌ WRONG!</b>"]
    Start -->|"🧠 Smarter choice skips 4¢!"| Good["3¢ + 3¢<br/><b>2 coins ✅ OPTIMAL!</b>"]
```

**WHOA! Look what happened!**
Grabbing the `4¢` coin looked amazing at step 1—**but it trapped you into using 3 coins instead of 2!**

### The Golden Rule: Greedy vs. Dynamic Programming (DP)
Ask yourself one test question: **"Can I invent a tiny counter-example (like `[1, 3, 4]` for `6`) where picking the best-looking choice right now ruins the final answer?"**

```mermaid
flowchart TD
    Q{"Does picking the best choice RIGHT NOW<br/>EVER trap you or ruin a better future choice?"}
    Q -->|"NO! (Never hurts the future)"| YesG["✅ USE GREEDY!<br/>Super fast, simple code!"]
    Q -->|"YES! (Like Alien Coins [1, 3, 4])"| NoG["🛑 GREEDY FAILS!<br/>You must explore choices with<br/><b>Dynamic Programming (DP)</b> or Backtracking!"]
```

<details>
  <summary><b>🧠 Mini Quiz: Greedy or Dynamic Programming? (Click to check!)</b></summary>
  <br/>
  <table>
    <thead>
      <tr>
        <th>Problem Clue</th>
        <th>Greedy Works?</th>
        <th>Why?</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>"Make change with <b>arbitrary weird coins</b> like <code>[1, 3, 4]</code>"</td>
        <td>❌ <b>NO (Use DP!)</b></td>
        <td>Alien Coins trap! Taking <code>4</code> blocks the better <code>3 + 3</code> answer.</td>
      </tr>
      <tr>
        <td>"Can the kangaroo reach the end? (<code>Jump Game</code>)"</td>
        <td>✅ <b>YES (Greedy!)</b></td>
        <td>A farther reach is ALWAYS strictly better — it never blocks any closer stone!</td>
      </tr>
      <tr>
        <td>"Pick max number of non-overlapping meetings"</td>
        <td>✅ <b>YES (Greedy!)</b></td>
        <td>Finishing earliest ALWAYS leaves the maximum remaining time for future meetings!</td>
      </tr>
      <tr>
        <td>"0/1 Knapsack: pack items of different weights &amp; values into a backpack"</td>
        <td>❌ <b>NO (Use DP!)</b></td>
        <td>Taking the highest-value item might leave awkward empty space that wastes capacity!</td>
      </tr>
    </tbody>
  </table>
</details>

---

## 5. Simple Python Code (Just Like the Stories)

### Pattern A: Stepping Stones (`55. Jump Game`)
```python
def can_jump(nums: list[int]) -> bool:
    farthest = 0

    for spot, power in enumerate(nums):
        if spot > farthest:                     # Can't even reach this stone!
            return False
        farthest = max(farthest, spot + power)  # Greedily stretch max reach!

    return True
```

### Pattern B: Assign Cookies (`455`)
```python
def find_content_children(greed: list[int], cookies: list[int]) -> int:
    greed.sort()
    cookies.sort()

    kid = 0
    for cookie in cookies:
        if kid < len(greed) and cookie >= greed[kid]:
            kid += 1  # Smallest working cookie feeds easiest kid!

    return kid
```

### Pattern C: Gas Station Circle (`134`)
```python
def can_complete_circuit(gas: list[int], cost: list[int]) -> int:
    if sum(gas) < sum(cost):
        return -1  # Not enough total fuel anywhere!

    tank = 0
    start = 0

    for i in range(len(gas)):
        tank += gas[i] - cost[i]
        if tank < 0:          # Ran dry! Start fresh at the next station!
            start = i + 1
            tank = 0

    return start
```

---

## 6. Your Practice Ladder (Easy → Hard)

*(Ready for you to add to `10-greedy/problems/` in this exact order!)*

1. **455. Assign Cookies** (Easy) — *Sort both; match smallest working cookie to easiest kid*
2. **860. Lemonade Change** (Easy) — *Always give `$10` bills as change before `$5` bills (save `$5`s!)*
3. **122. Best Time to Buy and Sell Stock II** (Medium) — *Greedily collect every single uphill price jump!*
4. **55. Jump Game** (Medium) — *Kangaroo stepping stones (`farthest` reach)*
5. **45. Jump Game II** (Medium) — *Count minimum jumps by jumping only when current reach ends*
6. **134. Gas Station** (Medium) — *Reset start whenever tank drops below 0*
7. **763. Partition Labels** (Medium) — *Stretch each cut to cover the last occurrence of every letter inside*
8. **135. Candy** (Hard) — *Two greedy passes: left-to-right, then right-to-left!*

---

## 7. Time & Space Explained Simply

Let's connect the official Big-O names straight back to our **Cashier** and **Kangaroo** stories:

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
      <td><b>Single-pass Greedy (Jump Game / Gas Station)</b></td>
      <td>You step across each of the <code>N</code> stones once, never walking back!</td>
      <td><b><code>O(N)</code> Time</b></td>
    </tr>
    <tr>
      <td><b>Sorting-first Greedy (Assign Cookies / Intervals)</b></td>
      <td>You sort the items first so the best choice is always right in front of you.</td>
      <td><b><code>O(N log N)</code> Time</b></td>
    </tr>
    <tr>
      <td><b>Extra memory used</b></td>
      <td>Usually just 1 or 2 tracking numbers (like <code>farthest</code> or <code>tank</code>)!</td>
      <td><b><code>O(1)</code> Space</b></td>
    </tr>
  </tbody>
</table>