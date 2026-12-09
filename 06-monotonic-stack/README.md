# 06. Monotonic Stack (and Monotonic Deque)

> **Think of it like this:** Put waiting items on a **single-line bench** where everyone stays neatly ordered from **tallest to shortest** (or shortest to tallest). The second a taller newcomer walks in, everyone shorter on the bench immediately gets their answer and leaves!

---

## 1. Story 1: The Waiting Room for Warmer Weather (`739. Daily Temperatures`)

Imagine daily temperatures lined up in a week: `[ 73, 74, 75, 71, 69, 72, 76 ]`.
For **every day**, you want to know: **"How many days do I have to wait until a WARMER day arrives?"**

### The Slow Way (Looking Forward One by One)
Stand on Monday (`73`), scan forward... stand on Tuesday (`74`), scan forward... stand on Wednesday (`75`), scan all the way to Sunday! If there are 100,000 days, checking ahead from every day takes forever!

### The Smart Way (The Waiting Bench = Monotonic Decreasing Stack!)
Instead of looking forward, walk **left to right once** and put every day that **hasn't found a warmer day yet** onto a **Waiting Bench (Stack)**:
* Whenever a new day arrives, peek at the **top of the bench**:
  * **Is today WARMER than the day sitting on top?**
  * **YES!** Pop that waiting day off the bench, yell **"Aha! Your wait is over! (`today - waiting_day` days)"**, and keep checking the next person on the bench!
  * **NO!** Today is cooler, so today joins the top of the bench and waits too!

Notice the magic: Because every shorter/cooler day gets kicked off whenever a warmer day arrives, the bench **ALWAYS stays sorted from hottest (bottom) to coolest (top)**! That's why it's called **Monotonic** (strictly one direction)!

```mermaid
flowchart LR
    New["☀️ New Day Arrives<br/>(Temp = 72°)"] --> Check{"Is 72° WARMER than<br/>top of Waiting Bench?"}
    Check -->|"YES! (Top is 69°, then 71°)"| Pop["🎉 POP them off!<br/>Record wait = today - their_day!<br/>Keep checking bench!"]
    Pop --> Check
    Check -->|"NO! (Top is 75°)"| Push["🪑 Sit 72° on top of bench<br/>Bench stays ordered: [75°, 72°]!"]
```

<details>
  <summary><b>👆 Click here to watch the Waiting Bench trace [73, 74, 75, 71, 69, 72, 76]</b></summary>
  <br/>
  <table>
    <thead>
      <tr>
        <th>Day</th>
        <th>Temp</th>
        <th>Who Gets Popped (Answer Found!)?</th>
        <th>Waiting Bench After (Temp @ Day)</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b>0</b></td>
        <td><code>73°</code></td>
        <td>Nobody (bench empty)</td>
        <td><code>[73@0]</code></td>
      </tr>
      <tr>
        <td><b>1</b></td>
        <td><code>74°</code></td>
        <td><code>73@0</code> popped! Wait = <code>1 - 0 = <b>1 day</b></code></td>
        <td><code>[74@1]</code></td>
      </tr>
      <tr>
        <td><b>2</b></td>
        <td><code>75°</code></td>
        <td><code>74@1</code> popped! Wait = <code>2 - 1 = <b>1 day</b></code></td>
        <td><code>[75@2]</code></td>
      </tr>
      <tr>
        <td><b>3</b></td>
        <td><code>71°</code></td>
        <td>Cooler than 75° — sit &amp; wait!</td>
        <td><code>[75@2, 71@3]</code></td>
      </tr>
      <tr>
        <td><b>4</b></td>
        <td><code>69°</code></td>
        <td>Cooler than 71° — sit &amp; wait!</td>
        <td><code>[75@2, 71@3, 69@4]</code></td>
      </tr>
      <tr>
        <td><b>5</b></td>
        <td><code>72°</code></td>
        <td><code>69@4</code> → <b>1 day</b>! <code>71@3</code> → <b>2 days</b>! (Stops at 75°)</td>
        <td><code>[75@2, 72@5]</code></td>
      </tr>
      <tr>
        <td><b>6</b></td>
        <td><code>76°</code></td>
        <td><code>72@5</code> → <b>1 day</b>! <code>75@2</code> → <b>4 days</b>!</td>
        <td><code>[76@6]</code> (Ends → wait = 0)</td>
      </tr>
    </tbody>
  </table>
  <p><b>Final Answer:</b> <code>[1, 1, 4, 2, 1, 1, 0]</code> — solved in ONE smooth pass!</p>
</details>

---

## 2. The 2 Flavors Cheat Sheet (Never Mix Them Up!)

<table>
  <thead>
    <tr>
      <th>What Are You Searching For?</th>
      <th>Bench Order (Bottom → Top)</th>
      <th>Pop Rule When New Item Arrives</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>Next GREATER</b> (<code>496</code>, <code>503</code>, <code>739</code>, <code>901</code>)</td>
      <td><b>Decreasing</b> (Tallest at bottom, shortest on top)</td>
      <td>Pop while <code>new &gt; stack[-1]</code></td>
    </tr>
    <tr>
      <td><b>Next SMALLER</b> (<code>84. Histogram</code>)</td>
      <td><b>Increasing</b> (Shortest at bottom, tallest on top)</td>
      <td>Pop while <code>new &lt; stack[-1]</code></td>
    </tr>
  </tbody>
</table>

---

## 3. ICONIC HARD BOSS #1: Largest Rectangle in Histogram (`84`)

### The Analogy: Expanding Wooden Planks!
Imagine bar heights `[ 2, 1, 5, 6, 2, 3 ]`.
Stand on ANY single bar (say height `5`), and stretch a wooden board **LEFT** and **RIGHT** as far as possible at height `5`:
* You can stretch through taller bars (`6` holds up `5` easily!).
* You **CRASH** the instant you hit a **SHORTER bar** on the left (`1`) or a **SHORTER bar** on the right (`2`)!

$$\text{Width of bar's rectangle} = \text{right\_smaller\_index} - \text{left\_smaller\_index} - 1$$

Keep a **Monotonic Increasing Bench** (storing indices):
* When a **SHORTER** bar arrives at `i`, pop the taller bar `h` on top!
  * Its **Right Wall** is `i` (the newcomer that just popped it!).
  * Its **Left Wall** is whatever is **still sitting right underneath it** on the bench (`stack[-1]`)!
* **Pro Trick:** Append a fake **`0`** bar at the very end (`heights + [0]`) so every bar left on the bench gets flushed out automatically!

<details>
  <summary><b>👆 Click here to watch Histogram trace [2, 1, 5, 6, 2, 3] (+ fake 0)</b></summary>
  <br/>
  <table>
    <thead>
      <tr>
        <th>Index <code>i</code> (Height)</th>
        <th>Popped Bar (Height)</th>
        <th>Left Wall / Right Wall</th>
        <th>Width × Height = Area</th>
        <th>Best Area</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><code>0</code> (<code>2</code>)</td>
        <td>—</td>
        <td>Push <code>0</code></td>
        <td>—</td>
        <td><code>0</code></td>
      </tr>
      <tr>
        <td><code>1</code> (<code>1</code>)</td>
        <td>Bar <code>0</code> (ht <code>2</code>)</td>
        <td>Left <code>-1</code>, Right <code>1</code></td>
        <td><code>1 × 2 = 2</code></td>
        <td><code>2</code></td>
      </tr>
      <tr>
        <td><code>2</code> (<code>5</code>), <code>3</code> (<code>6</code>)</td>
        <td>—</td>
        <td>Bench grows: <code>[1, 2, 3]</code></td>
        <td>—</td>
        <td><code>2</code></td>
      </tr>
      <tr>
        <td><code>4</code> (<code>2</code>)</td>
        <td>Bar <code>3</code> (ht <code>6</code>)</td>
        <td>Left <code>2</code>, Right <code>4</code></td>
        <td><code>1 × 6 = 6</code></td>
        <td><code>6</code></td>
      </tr>
      <tr>
        <td><code>4</code> (<code>2</code>)</td>
        <td>Bar <code>2</code> (ht <code>5</code>)</td>
        <td>Left <code>1</code>, Right <code>4</code></td>
        <td><b><code>2 × 5 = 10</code> 🏆</b></td>
        <td><b><code>10</code> 🏆</b></td>
      </tr>
      <tr>
        <td><code>5</code> (<code>3</code>), <code>6</code> (<code>0</code>)</td>
        <td>Flush <code>5(3)</code>, <code>4(2)</code>, <code>1(1)</code></td>
        <td>Areas: <code>3</code>, <code>8</code>, <code>6</code></td>
        <td>Max stays <code>10</code></td>
        <td><b><code>10</code> 🏆</b></td>
      </tr>
    </tbody>
  </table>
</details>

---

## 4. ICONIC HARD BOSS #2: Monotonic Deque (`239. Sliding Window Maximum`)

### The Analogy: The VIP Clubhouse Line!
A **Deque** (`collections.deque`) is just a waiting bench with **TWO DOORS** (front AND back)!
Suppose a window of size `k = 3` slides across `[ 1, 3, -1, -3, 5, 3 ]`, and you want the **biggest number in every window**:
1. **Back Door (Kick out weaklings):** When a stronger newcomer (`5`) walks in the back door, kick out everyone weaker (`-3, -1, 3`) from the back — they can NEVER be the champion while `5` is in the room!
2. **Front Door (Kick out expired champs):** If the champion at the front door slid outside the window (`front_index <= i - k`), kick them out the front!
3. **Read the Winner:** The **FRONT of the deque** is ALWAYS the **#1 champion** of the current window!

```mermaid
flowchart LR
    Front["🚪 FRONT DOOR<br/>🏆 Current Window Max!<br/>(Kick out if expired)"] --- Bench["VIP Deque (Big → Small)<br/>[ 3 , -1 , -3 ]"] --- Back["🚪 BACK DOOR<br/>Newcomer arrives!<br/>(Kick out anyone smaller!)"]
```

---

## 5. WAIT! When Do You NOT Use Monotonic Stack? (Constraint Lock-In)

```mermaid
flowchart TD
    Q{"Does the problem ask for 'NEXT greater/smaller',<br/>'span / days until warmer', 'histogram rectangle',<br/>or 'max in every sliding window'?"}
    Q -->|"YES!"| YesMS["✅ USE MONOTONIC STACK / DEQUE!<br/>(Tip: Always store INDICES on the stack, not values!)"]
    Q -->|"NO (Need the K-th largest overall, or global min/max dynamically)"| NoMS["🛑 Use a <b>Heap (Priority Queue)</b> instead!<br/>A Monotonic Stack discards popped items forever."]
```

---

## 6. Simple Python Code (Just Like the Stories)

### Pattern A: Waiting Bench (`739. Daily Temperatures`)
```python
def daily_temperatures(temps: list[int]) -> list[int]:
    ans = [0] * len(temps)
    bench = []  # Stores day INDICES waiting for a warmer day!

    for today, temp in enumerate(temps):
        while bench and temp > temps[bench[-1]]:
            old_day = bench.pop()
            ans[old_day] = today - old_day
        bench.append(today)

    return ans
```

### Pattern B: Expanding Planks (`84. Largest Rectangle in Histogram`)
```python
def largest_rectangle_area(heights: list[int]) -> int:
    bench = []  # Monotonic Increasing indices
    best = 0

    for i, h in enumerate(heights + [0]):  # Fake 0 flushes everyone at the end!
        while bench and h < heights[bench[-1]]:
            tall_height = heights[bench.pop()]
            left_wall = bench[-1] if bench else -1
            width = i - left_wall - 1
            best = max(best, tall_height * width)
        bench.append(i)

    return best
```

### Pattern C: VIP Clubhouse (`239. Sliding Window Maximum`)
```python
from collections import deque

def max_sliding_window(nums: list[int], k: int) -> list[int]:
    vip = deque()  # Stores indices; front is ALWAYS the max!
    result = []

    for i, num in enumerate(nums):
        while vip and nums[vip[-1]] <= num:
            vip.pop()               # Kick weaker folks out the back!
        vip.append(i)

        if vip[0] <= i - k:
            vip.popleft()           # Kick expired champ out the front!

        if i >= k - 1:
            result.append(nums[vip[0]])

    return result
```

---

## 7. Your Practice Ladder (Easy → Hard)

1. [496. Next Greater Element I](./problems/496-next-greater-element-i.md) — *Pure Waiting Bench + HashMap lookup*
2. [739. Daily Temperatures](./problems/739-daily-temperatures.md) — *Store indices to measure wait distance*
3. [901. Online Stock Span](./problems/901-online-stock-span.md) — *Look backward instead of forward!*
4. [503. Next Greater Element II](./problems/503-next-greater-element-ii.md) — *Circular array trick: loop twice (`2 * n`) using `i % n`!*
5. [239. Sliding Window Maximum](./problems/239-sliding-window-maximum.md) — **Monotonic Deque** *(VIP Clubhouse!)*
6. [84. Largest Rectangle in Histogram](./problems/84-largest-rectangle-in-histogram.md) — **Hard Boss** *(Expanding Wooden Planks!)*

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
      <td><b>Why is a <code>while</code> inside a <code>for</code> STILL fast?!</b></td>
      <td>Every single person sits on the bench <b>ONCE</b> and gets popped off <b>AT MOST ONCE</b>! For <code>N</code> items, that's at most <code>2N</code> moves total!</td>
      <td><b><code>O(N)</code> Time</b></td>
    </tr>
    <tr>
      <td><b>Size of the Waiting Bench</b></td>
      <td>Worst case (e.g., temperatures drop every single day), all <code>N</code> days sit on the bench at once.</td>
      <td><b><code>O(N)</code> Space</b></td>
    </tr>
  </tbody>
</table>