# 04. Prefix Sum

> **Think of it like this:** Instead of recounting the same pile of coins over and over again, keep a **running total notebook** so you can find the sum of *any* middle stretch with **one tiny subtraction**!

---

## 1. Story 1: The Piggy Bank Notebook

Imagine you drop coins into a piggy bank every day for 5 days:
* **Mon:** `$3`
* **Tue:** `$1`
* **Wed:** `$4`
* **Thu:** `$2`
* **Fri:** `$5`

Now your friend keeps asking you 100 annoying questions:
* *"How much did you save from Tuesday to Thursday?"*
* *"How much did you save from Monday to Friday?"*
* *"How much did you save from Wednesday to Friday?"*

### The Slow Way (Recounting Every Time)
Every time your friend asks, you pull out your fingers and add the days one by one all over again! If there were 10,000 days, your brain would melt!

### The Smart Way (The Piggy Bank Notebook!)
Every night, right after dropping coins in, write down the **TOTAL money inside the piggy bank since Day 0**:

```mermaid
flowchart LR
    D0["Day 0 (Start)<br/><b>Total: $0</b>"] -->|"+ $3 (Mon)"| D1["After Mon<br/><b>Total: $3</b>"]
    D1 -->|"+ $1 (Tue)"| D2["After Tue<br/><b>Total: $4</b>"]
    D2 -->|"+ $4 (Wed)"| D3["After Wed<br/><b>Total: $8</b>"]
    D3 -->|"+ $2 (Thu)"| D4["After Thu<br/><b>Total: $10</b>"]
    D4 -->|"+ $5 (Fri)"| D5["After Fri<br/><b>Total: $15</b>"]
```

Now your friend asks: **"How much did you save from Tuesday through Thursday?"**

Look at your notebook:
* By the end of **Thursday**, you had **`$10`** total.
* Before **Tuesday** started (end of Monday), you already had **`$3`**.
* So the money added during **Tue + Wed + Thu** MUST be:
  $$10 - 3 = \mathbf{7}$$

Check by hand: $1 + 4 + 2 = 7$! **One single subtraction**, even if the stretch was 10,000 days long!

> 💡 **Golden Rule:** Always start your notebook with **`0`** at Day 0! That way, even if someone asks for Monday through Wednesday, `Total(Wed) - Total(Day 0) = 8 - 0 = 8` works with **zero special `if` statements**!

---

## 2. Story 2: Two Flashlights in a Dark Hallway (Product Except Self)

What if the problem asks: **"Multiply EVERY number in `[1, 2, 3, 4]` EXCEPT the one you are standing on — and you are NOT allowed to divide!"**

Imagine 4 kids holding number cards in a dark hallway: `[ 1,  2,  3,  4 ]`.
You are standing at **`3`** (spot 2). How do you multiply everyone *except* yourself?

1. **Shine a flashlight LEFT:** Multiply everyone to your left (`1 * 2 = 2`).
2. **Shine a flashlight RIGHT:** Multiply everyone to your right (`4`).
3. **Combine both beams:** `Left * Right = 2 * 4 = 8`!

```mermaid
flowchart LR
    subgraph Hallway["Standing at 3 (Index 2)"]
        direction LR
        L["🔦 Left Beam<br/>1 * 2 = <b>2</b>"] --- Me["🧍 YOU<br/>(Skip 3!)"] --- R["🔦 Right Beam<br/><b>4</b>"]
    end
    Hallway -->|"Multiply Left * Right"| Ans["🎉 Answer for spot 2:<br/><b>2 * 4 = 8</b>"]
```

Instead of shining the flashlight from scratch for every kid, walk down the hallway **once left-to-right** writing down the running Left Product, then walk back **once right-to-left** multiplying by the running Right Product!

---

## 3. Let's Solve 3 Real Problems Together (Interactive!)

### Problem 1 (Easy): Instant Range Sum Queries
**Question:** Given `[3, 1, 4, 2, 5]`, quickly answer: What is the sum from index `1` to index `3` (`[1, 4, 2]`)?

<details>
  <summary><b>👆 Click here to see the Piggy Bank Notebook table</b></summary>
  <br/>
  <table>
    <thead>
      <tr>
        <th>Position</th>
        <th>Start (Day 0)</th>
        <th>Index 0</th>
        <th>Index 1</th>
        <th>Index 2</th>
        <th>Index 3</th>
        <th>Index 4</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b>Daily Coins (<code>nums</code>)</b></td>
        <td>—</td>
        <td><code>3</code></td>
        <td><code>1</code></td>
        <td><code>4</code></td>
        <td><code>2</code></td>
        <td><code>5</code></td>
      </tr>
      <tr>
        <td><b>Notebook (<code>prefix</code>)</b></td>
        <td><code>0</code></td>
        <td><code>3</code></td>
        <td><code>4</code></td>
        <td><code>8</code></td>
        <td><code>10</code></td>
        <td><code>15</code></td>
      </tr>
      <tr>
        <td><b><code>prefix</code> index</b></td>
        <td><code>prefix[0]</code></td>
        <td><code>prefix[1]</code></td>
        <td><code>prefix[2]</code></td>
        <td><code>prefix[3]</code></td>
        <td><code>prefix[4]</code></td>
        <td><code>prefix[5]</code></td>
      </tr>
    </tbody>
  </table>
  <p><b>Formula for slice <code>[L ... R]</code>:</b> <code>prefix[R + 1] - prefix[L]</code></p>
  <p><b>Slice <code>[1 ... 3]</code>:</b> <code>prefix[4] - prefix[1] = 10 - 3 = 7</code>!</p>
</details>

---

### Problem 2 (Medium): Product of Array Except Self (`[1, 2, 3, 4]`)
**Question:** Return an array where each spot holds the product of all other numbers (no division!).

<details>
  <summary><b>👆 Click here to watch the Left & Right Flashlight passes</b></summary>
  <br/>
  <table>
    <thead>
      <tr>
        <th>Spot</th>
        <th>Index 0</th>
        <th>Index 1</th>
        <th>Index 2</th>
        <th>Index 3</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b>Numbers (<code>nums</code>)</b></td>
        <td><code>1</code></td>
        <td><code>2</code></td>
        <td><code>3</code></td>
        <td><code>4</code></td>
      </tr>
      <tr>
        <td><b>🔦 Pass 1: Product of everyone LEFT</b></td>
        <td><code>1</code></td>
        <td><code>1</code></td>
        <td><code>2</code></td>
        <td><code>6</code></td>
      </tr>
      <tr>
        <td><b>🔦 Pass 2: Product of everyone RIGHT</b></td>
        <td><code>24</code></td>
        <td><code>12</code></td>
        <td><code>4</code></td>
        <td><code>1</code></td>
      </tr>
      <tr>
        <td><b>Multiply Left * Right (Final Answer!)</b></td>
        <td><b><code>24</code></b></td>
        <td><b><code>12</code></b></td>
        <td><b><code>8</code></b></td>
        <td><b><code>6</code></b></td>
      </tr>
    </tbody>
  </table>
</details>

---

### Problem 3 (Medium Boss): Subarray Sum Equals K (With Negative Numbers!)
**Question:** Given `[1, 2, 3]` and `k = 3`, count how many side-by-side stretches add up to `3`. (And remember: arrays can have **negative numbers**, which break Sliding Window!)

**The Super Combo (Piggy Bank Notebook + HashMap Labeled Crates!):**
Imagine your piggy bank currently holds **`$15`**, and you want to know if you just saved **`$5`** (`k = 5`) over some recent stretch.
Ask one simple question:
> **"Was my piggy bank ever at `$10` (`15 - 5`) on an earlier day?"**

If your notebook had `$10` earlier, then **every single coin between that `$10` day and today's `$15` MUST add up to `$5`!**
Store every past notebook total in a **HashMap (weighing scales)** to count how many times each past total appeared!

<details>
  <summary><b>👆 Click here to trace [1, 2, 3] with k = 3</b></summary>
  <br/>
  <table>
    <thead>
      <tr>
        <th>Step</th>
        <th>Coin</th>
        <th>Running Total</th>
        <th>Needed Past Total (<code>total - 3</code>)</th>
        <th>Seen Before in HashMap?</th>
        <th>Matches Found</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b>Start</b></td>
        <td>—</td>
        <td><code>0</code></td>
        <td>—</td>
        <td>Start HashMap with <code>{0: 1}</code> (Day 0!)</td>
        <td><code>0</code></td>
      </tr>
      <tr>
        <td><b>1</b></td>
        <td><code>+1</code></td>
        <td><code>1</code></td>
        <td><code>1 - 3 = -2</code></td>
        <td>❌ No (add <code>1</code> → <code>{0:1, 1:1}</code>)</td>
        <td><code>0</code></td>
      </tr>
      <tr>
        <td><b>2</b></td>
        <td><code>+2</code></td>
        <td><code>3</code></td>
        <td><code>3 - 3 = 0</code></td>
        <td>✅ YES! <code>0</code> appeared <b>1</b> time! (<code>[1, 2]</code>)</td>
        <td><b><code>1</code></b></td>
      </tr>
      <tr>
        <td><b>3</b></td>
        <td><code>+3</code></td>
        <td><code>6</code></td>
        <td><code>6 - 3 = 3</code></td>
        <td>✅ YES! <code>3</code> appeared <b>1</b> time! (<code>[3]</code>)</td>
        <td><b><code>2</code> 🏆</b></td>
      </tr>
    </tbody>
  </table>
</details>

---

## 4. WAIT! When Do You NOT Use Prefix Sum? (Constraint Lock-In)

Prefix Sum has **one giant weakness**: **Changing the numbers!**

Imagine your piggy bank notebook is finished for all 365 days of the year.
Suddenly someone sneaks back to **Day 2** and swaps `$1` for `$100`!
Uh oh! Now **Days 2, 3, 4, 5 ... all the way to Day 365** in your notebook are WRONG! You have to erase and rewrite the whole notebook!

```mermaid
flowchart TD
    Q1{"Do you need sums/products of<br/>slices, OR subarray sums with NEGATIVES?"}
    Q1 -->|"NO"| NoPS["❌ Probably another pattern"]
    Q1 -->|"YES"| Q2{"Do the numbers in the array<br/>keep CHANGING between queries?"}
    Q2 -->|"NO (Array stays fixed!)"| YesPS["✅ USE PREFIX SUM!<br/>Instant O(1) answers!"]
    Q2 -->|"YES (Frequent updates + queries)"| NoPS2["🛑 Plain Prefix Sum is too slow to rewrite!<br/>(Advanced tools like Segment Tree / Fenwick Tree handle updates)"]
```

<details>
  <summary><b>🧠 Mini Quiz: Prefix Sum or Sliding Window? (Click to check!)</b></summary>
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
        <td>"Answer 10,000 queries for the sum between index <code>L</code> and <code>R</code> on a fixed array"</td>
        <td><b>Prefix Sum</b></td>
        <td>Build notebook once, then answer every query with 1 subtraction!</td>
      </tr>
      <tr>
        <td>"Count subarrays that sum to <code>k</code> (array has <b>negative numbers</b>)"</td>
        <td><b>Prefix Sum + HashMap</b></td>
        <td>Negatives break Sliding Window, but subtraction works with negatives!</td>
      </tr>
      <tr>
        <td>"Shortest subarray of <b>positive</b> numbers with sum at least <code>k</code>"</td>
        <td><b>Sliding Window</b></td>
        <td>All positive numbers + looking for shortest/longest = Hungry Caterpillar!</td>
      </tr>
    </tbody>
  </table>
</details>

---

## 5. Simple Python Code (Just Like the Stories)

### Pattern A: Piggy Bank Notebook (Range Sum)
```python
def build_notebook(coins: list[int]) -> list[int]:
    prefix = [0] * (len(coins) + 1)     # Start with Day 0 = 0!
    for i, coin in enumerate(coins):
        prefix[i + 1] = prefix[i] + coin
    return prefix

def sum_between(prefix: list[int], left: int, right: int) -> int:
    # Total saved from day 'left' through day 'right'
    return prefix[right + 1] - prefix[left]
```

### Pattern B: Two Flashlights (`Product of Array Except Self`)
```python
def product_except_self(nums: list[int]) -> list[int]:
    n = len(nums)
    result = [1] * n

    # Pass 1: Left flashlight (product of everyone to my left)
    left_beam = 1
    for i in range(n):
        result[i] = left_beam
        left_beam *= nums[i]

    # Pass 2: Right flashlight (multiply by everyone to my right)
    right_beam = 1
    for i in range(n - 1, -1, -1):
        result[i] *= right_beam
        right_beam *= nums[i]

    return result
```

### Pattern C: Piggy Bank + Labeled Crates (`Subarray Sum Equals K`)
```python
def subarray_sum_equals_k(nums: list[int], k: int) -> int:
    past_totals = {0: 1}  # Day 0 started at $0 (seen 1 time!)
    running_total = 0
    count = 0

    for num in nums:
        running_total += num
        needed = running_total - k
        count += past_totals.get(needed, 0)
        past_totals[running_total] = past_totals.get(running_total, 0) + 1

    return count
```

---

## 6. Your Practice Ladder (Easy → Hard)

1. [238. Product of Array Except Self](./problems/238-product-of-array-except-self.md) — *Left Flashlight pass + Right Flashlight pass*
2. [560. Subarray Sum Equals K](../05-hashmap-frequency-map/problems/560-subarray-sum-equals-k.md) — *Piggy Bank Notebook + HashMap memory*

*(Great bonus practice to add later: `303. Range Sum Query`, `724. Find Pivot Index`, `525. Contiguous Array`)*

---

## 7. Time & Space Explained Simply

Let's connect the official Big-O names straight back to our **Piggy Bank Notebook** story:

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
      <td><b>Writing the notebook once</b></td>
      <td>You walk through all <code>N</code> days once to write down every nightly total.</td>
      <td><b><code>O(N)</code> Time</b></td>
    </tr>
    <tr>
      <td><b>Answering any range question</b></td>
      <td>One single subtraction (<code>Thursday - Monday</code>), no matter how many days!</td>
      <td><b><code>O(1)</code> Time</b></td>
    </tr>
    <tr>
      <td><b>Storing the notebook</b></td>
      <td>You write down <code>N + 1</code> running totals on paper.</td>
      <td><b><code>O(N)</code> Space</b></td>
    </tr>
    <tr>
      <td><b>Two Flashlights (reusing output array)</b></td>
      <td>You write directly into the final answer sheet — zero extra scratch paper!</td>
      <td><b><code>O(1)</code> Extra Space</b></td>
    </tr>
  </tbody>
</table>