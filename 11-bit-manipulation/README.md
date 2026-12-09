# 11. Bit Manipulation

> **Think of it like this:** Inside a computer, every number is just a **row of ON/OFF light switches** (`1` = ON, `0` = OFF). Instead of doing slow loops or buying HashMap crates, you can flip switches directly at lightning speed using **zero extra space**!

---

## 1. Story 1: The Row of Magic Light Switches (Binary Basics)

Imagine 4 light bulbs above your desk worth **`8`**, **`4`**, **`2`**, and **`1`** points.
Turn switches ON (`1`) or OFF (`0`) and add the glowing bulbs!
* `0 1 0 1` = `4 + 1 = 5`
* `0 1 1 0` = `4 + 2 = 6`

### The 5 Superpower Switch Buttons (The Only Ones You Need!)

<table>
  <thead>
    <tr>
      <th>Operator</th>
      <th>Kid-Friendly Nickname</th>
      <th>Simple Rule</th>
      <th>Tiny Example (<code>5 = 101</code>, <code>3 = 011</code>)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b><code>&amp;</code> (AND)</b></td>
      <td>Strict Teacher</td>
      <td>ON only if <b>BOTH</b> switches are ON</td>
      <td><code>101 &amp; 011 = 001</code> (<code>1</code>)</td>
    </tr>
    <tr>
      <td><b><code>|</code> (OR)</b></td>
      <td>Chill Teacher</td>
      <td>ON if <b>EITHER</b> switch is ON</td>
      <td><code>101 | 011 = 111</code> (<code>7</code>)</td>
    </tr>
    <tr>
      <td><b><code>^</code> (XOR)</b></td>
      <td><b>Twin Eraser!</b></td>
      <td>ON only if switches are <b>DIFFERENT</b></td>
      <td><code>101 ^ 011 = 110</code> (<code>6</code>)</td>
    </tr>
    <tr>
      <td><b><code>&lt;&lt; 1</code></b></td>
      <td>Double Machine</td>
      <td>Slide switches left (multiplies by <b>2</b>)</td>
      <td><code>5 &lt;&lt; 1 = 10</code> (<code>101 → 1010</code>)</td>
    </tr>
    <tr>
      <td><b><code>&gt;&gt; 1</code></b></td>
      <td>Halving Machine</td>
      <td>Slide switches right (divides by <b>2</b>)</td>
      <td><code>5 &gt;&gt; 1 = 2</code> (<code>101 → 10</code>)</td>
    </tr>
  </tbody>
</table>

---

## 2. SUPERPOWER #1: The XOR "Twin Eraser" (`136. Single Number`)

Memorize these **TWO magical laws of XOR (`^`)**:
1. **Twins vaporize each other:** $x \oplus x = 0$ *(exact same switches cancel out completely!)*
2. **Zero changes nothing:** $x \oplus 0 = x$
3. **Order doesn't matter!** ($a \oplus b \oplus a = (a \oplus a) \oplus b = 0 \oplus b = b$)

### The Analogy: Pairing Up Socks in the Dark!
**Question (`136. Single Number`):** Every number in `[ 4, 1, 2, 1, 2 ]` appears **TWICE**, except ONE lonely number. Find it using **ZERO extra memory**!

Just XOR every single number together! Every matching pair (`1 ^ 1`, `2 ^ 2`) explodes into `0`, leaving ONLY the lonely sock **`4`**!

```mermaid
flowchart LR
    Pile["🧦 Messy Sock Pile:<br/>4 ^ 1 ^ 2 ^ 1 ^ 2"] -->|"Regroup twins<br/>(Order doesn't matter!)"| Pairs["(1 ^ 1) ^ (2 ^ 2) ^ 4"]
    Pairs -->|"Twins vaporize to 0!"| Zero["0 ^ 0 ^ 4"]
    Zero --> Winner["🎉 Lonely Sock = <b>4</b>!<br/>(Zero extra space!)"]
```

**Bonus Twist (`268. Missing Number`):** Given `[3, 0, 1]` (missing one number from `0..3`), XOR all array values WITH `0, 1, 2, 3`! Every present number pairs up and vaporizes — leaving ONLY the missing **`2`**!

---

## 3. FAMOUS NAMED ALGORITHM: Brian Kernighan's Trick (`n & (n - 1)`)

> **Why the name?** Computer science legend **Brian Kernighan** (co-creator of C!) popularized this 1-line miracle: **`n & (n - 1)` ALWAYS zaps the RIGHTMOST `1`-bit and leaves every other bit untouched!**

### Why Does `n & (n - 1)` Work? (Watch the Light Switches!)
Take `n = 12` (`1 1 0 0`).
Subtracting `1` (`n - 1 = 11 = 1 0 1 1`) flips the **rightmost `1` to `0`**, and flips all trailing `0`s after it to `1`!
Now press **AND (`&`)** on them:
* Everything **to the left** stayed identical → survives!
* The **rightmost `1` and everything after it** are exact opposites → **ZAPPED TO `0`!**

```mermaid
flowchart LR
    N["n = 12 → <b>1 1 0 0</b><br/>(2 glowing bulbs)"] -->|"n = n &amp; (n - 1)<br/>⚡ Zap rightmost 1!"| N1["n = 8 → <b>1 0 0 0</b><br/>(1 glowing bulb)"]
    N1 -->|"n = n &amp; (n - 1)<br/>⚡ Zap rightmost 1!"| N2["n = 0 → <b>0 0 0 0</b><br/>🎉 Done in 2 zaps!"]
```

### Two Classic Problems Instantly Destroyed by `n & (n - 1)`:
1. **`191. Number of 1 Bits` (Hamming Weight):** Keep zapping `n = n & (n - 1)` until `n == 0` — the number of zaps IS the exact count of `1`s!
2. **`231. Power of Two` (`1, 2, 4, 8, 16...`):** A Power of Two has **EXACTLY ONE glowing bulb** (`1000`). So if you zap its rightmost `1` ONCE and it instantly becomes `0`, it MUST be a Power of Two!
   $$\text{isPowerOfTwo}(n) \iff (n > 0) \text{ and } (n \ \& \ (n - 1) == 0)$$

<details>
  <summary><b>👆 Click here to check Power of Two on 8 vs. 6!</b></summary>
  <br/>
  <table>
    <thead>
      <tr>
        <th>Number <code>n</code></th>
        <th>Binary <code>n</code></th>
        <th>Binary <code>n - 1</code></th>
        <th><code>n &amp; (n - 1)</code></th>
        <th>Power of Two?</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><code>8</code></td>
        <td><code>1 0 0 0</code></td>
        <td><code>0 1 1 1</code></td>
        <td><b><code>0 0 0 0</code> (0!)</b></td>
        <td>✅ <b>YES!</b> (Only 1 glowing bulb!)</td>
      </tr>
      <tr>
        <td><code>6</code></td>
        <td><code>0 1 1 0</code></td>
        <td><code>0 1 0 1</code></td>
        <td><code>0 1 0 0</code> (4 ≠ 0)</td>
        <td>❌ <b>NO!</b> (Had 2 glowing bulbs!)</td>
      </tr>
    </tbody>
  </table>
</details>

---

## 4. Quick Bitmask Toolkit (Checking, Setting, Flipping Switch #`k`)

Suppose you want to control **switch #`k`** (counting from right, starting at `0`):
* **Check if switch `k` is ON:** `(n >> k) & 1`
* **Turn switch `k` ON:** `n | (1 << k)`
* **Turn switch `k` OFF:** `n & ~(1 << k)`
* **Flip switch `k`:** `n ^ (1 << k)`
* **Quick Odd/Even Check:** `n & 1` (`1` = Odd, `0` = Even!)

---

## 5. WAIT! When Do You Use Bit Manipulation vs. Normal Code? (Constraint Lock-In)

```mermaid
flowchart TD
    Q{"Do you see clues like: 'appears twice except one',<br/>'without using + or -', 'O(1) extra space',<br/>'power of two', or 'count 1 bits'?"}
    Q -->|"YES!"| YesB["✅ USE BIT MANIPULATION!<br/>XOR Twin Eraser or Brian Kernighan's trick!"]
    Q -->|"NO (Normal business logic / readability matters)"| NoB["🛑 Write clean, readable code!<br/>Don't use clever bit hacks when a clear <code>if</code> or HashMap works better."]
```

---

## 6. Simple Python Code (Just Like the Stories)

### Pattern A: XOR Twin Eraser (`136. Single Number`)
```python
def single_number(nums: list[int]) -> int:
    survivor = 0
    for num in nums:
        survivor ^= num  # Every matching pair vaporizes into 0!
    return survivor
```

### Pattern B: Brian Kernighan's Bit Zapper (`191. Number of 1 Bits`)
```python
def hamming_weight(n: int) -> int:
    zaps = 0
    while n:
        n &= (n - 1)  # Zap the rightmost glowing 1-bit!
        zaps += 1
    return zaps
```

### Pattern C: DP + Right-Shift (`338. Counting Bits` for `0..n`)
```python
def count_bits(n: int) -> list[int]:
    # Bits in 'i' = bits in 'i // 2' (i >> 1) PLUS the last switch (i & 1)!
    bits = [0] * (n + 1)
    for i in range(1, n + 1):
        bits[i] = bits[i >> 1] + (i & 1)
    return bits
```

---

## 7. Your Practice Ladder (Easy → Hard)

1. [136. Single Number](../01-hashmap-frequency-map/problems/136-single-number.md) — *Pure XOR Twin Eraser*
2. **231. Power of Two** (Easy) — *One-line Brian Kernighan check!*
3. **191. Number of 1 Bits** (Easy) — *Count Brian Kernighan zaps*
4. **268. Missing Number** (Easy) — *XOR array values with `0..n`*
5. **338. Counting Bits** (Easy) — *`bits[i >> 1] + (i & 1)`*
6. **190. Reverse Bits** (Easy) — *Shift result left, pull last bit from `n`, shift `n` right*
7. **371. Sum of Two Integers** (Medium) — *XOR adds without carry; `(a & b) << 1` computes carry!*
8. **260. Single Number III** (Medium) — *Find two lonely numbers by splitting on their lowest differing bit (`xor & -xor`)!*

---

## 8. Time & Space Explained Simply

<table>
  <thead>
    <tr>
      <th>Operation</th>
      <th>What It Means in Our Switch Story</th>
      <th>Big-O Name</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>Single bit trick (Power of Two / Check switch)</b></td>
      <td>The CPU flips all 32 or 64 switches in <b>1 single clock tick</b>!</td>
      <td><b><code>O(1)</code> Time</b></td>
    </tr>
    <tr>
      <td><b>Brian Kernighan's Loop (<code>191</code>)</b></td>
      <td>Loops ONLY as many times as there are glowing <code>1</code>-bits (at most 32 times for a 32-bit int!).</td>
      <td><b><code>O(k)</code> ≤ <code>O(1)</code> Time</b></td>
    </tr>
    <tr>
      <td><b>XOR over an array (<code>136</code> / <code>268</code>)</b></td>
      <td>Walks across all <code>N</code> socks once while holding only <b>1 single number</b>!</td>
      <td><b><code>O(N)</code> Time, <code>O(1)</code> Space</b></td>
    </tr>
  </tbody>
</table>