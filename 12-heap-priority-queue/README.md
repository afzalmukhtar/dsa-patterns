# 12. Heap / Priority Queue

> **Think of it like this:** A normal grocery line serves whoever arrived first. A **Heap** is a **Hospital ER Triage Board** — no matter who walks through the door, the **most urgent (smallest or biggest)** person ALWAYS floats straight to the #1 spot!

---

## 1. Story 1: The Hospital ER Triage Board (Min-Heap & Max-Heap)

Imagine you run a busy Emergency Room. Patients keep arriving with urgency scores (`1` = super urgent, `10` = paper cut):
* **Normal Line (Queue):** Paper cut arrived first, so heart attack waits behind them! ❌
* **Re-sorting the clipboard every time someone walks in:** Takes way too long! ❌
* **Heap (Priority Queue):** A magical self-organizing pyramid where the **#1 most urgent person is ALWAYS sitting right at the top peak**!
  * **Min-Heap:** **SMALLEST** number is always at the top peak (Python's built-in `heapq` default!).
  * **Max-Heap:** **BIGGEST** number is always at the top peak *(Python trick: just multiply numbers by `-1` when putting them in, and flip back when taking them out!)*.

```mermaid
flowchart TD
    Top["🚨 TOP PEAK: <b>1</b> (Most Urgent!)<br/>Grab instantly!"] --> L["3"]
    Top --> R["5"]
    L --> LL["8"]
    L --> LR["7"]
    R --> RL["9"]
    R --> RR["10"]
```

> 💡 **Don't get fooled!** A Heap is **NOT completely sorted** from left to right — the ONLY guarantee is that every parent is stronger than its two kids, so the **#1 champion is ALWAYS at the very top**!

---

## 2. Story 2: The Tiny VIP Table (The "Top K Largest" Secret!)

**Question (`215. Kth Largest Element`):** Find the **3rd largest** number in `[ 3, 2, 1, 5, 6, 4 ]` (`k = 3`).

### The Counter-Intuitive Secret That Tricks Everyone!
To find the **K LARGEST** numbers, use a **MIN-Heap** of size `K`! **WAIT — WHY a MIN-Heap?!**

Imagine a tiny VIP Club Table with **ONLY 3 seats (`k = 3`)** for the 3 richest billionaires:
1. Guests walk in one by one and sit at the table.
2. The moment a **4th person** tries to squeeze in, the bouncer kicks out the **POOREST (SMALLEST!)** person currently at the table!
3. After ALL guests have walked past the club, who are the 3 people still sitting at the table? **The 3 RICHEST people in the whole room!**
4. And who is sitting at the **TOP** of the Min-Heap (the poorest of the top 3)? **The EXACT 3rd largest number!**

```mermaid
flowchart LR
    Guest["🚶 New Guest Arrives"] --> Sit["Sit at VIP Table<br/>(Min-Heap)"]
    Sit --> Full{"More than K<br/>people at table?"}
    Full -->|"YES!"| Kick["🥾 Bouncer kicks out<br/>SMALLEST person at top!"]
    Full -->|"NO"| Keep["✅ Keep waiting for next guest"]
```

<details>
  <summary><b>👆 Click here to watch the 3-Seat VIP Club find 3rd Largest in [3, 2, 1, 5, 6, 4]</b></summary>
  <br/>
  <table>
    <thead>
      <tr>
        <th>Guest Arrives</th>
        <th>Table Before Kick</th>
        <th>Size &gt; 3? (Kick Smallest!)</th>
        <th>VIP Table Survivors (Min-Heap)</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><code>3</code></td>
        <td><code>[3]</code></td>
        <td>No</td>
        <td><code>[3]</code></td>
      </tr>
      <tr>
        <td><code>2</code></td>
        <td><code>[2, 3]</code></td>
        <td>No</td>
        <td><code>[2, 3]</code></td>
      </tr>
      <tr>
        <td><code>1</code></td>
        <td><code>[1, 2, 3]</code></td>
        <td>No</td>
        <td><code>[1, 2, 3]</code></td>
      </tr>
      <tr>
        <td><code>5</code></td>
        <td><code>[1, 2, 3, 5]</code></td>
        <td>🥾 Kick <code>1</code>!</td>
        <td><code>[2, 3, 5]</code></td>
      </tr>
      <tr>
        <td><code>6</code></td>
        <td><code>[2, 3, 5, 6]</code></td>
        <td>🥾 Kick <code>2</code>!</td>
        <td><code>[3, 5, 6]</code></td>
      </tr>
      <tr>
        <td><code>4</code></td>
        <td><code>[3, 4, 5, 6]</code></td>
        <td>🥾 Kick <code>3</code>!</td>
        <td><code>[<b>4</b>, 5, 6]</code> → Top is <b><code>4</code> 🏆</b> (3rd largest!)</td>
      </tr>
    </tbody>
  </table>
</details>

> **Reverse Rule:** Want the **K SMALLEST** numbers? Use a **MAX-Heap** of size `K` (bouncer kicks out the BIGGEST)!

---

## 3. FAMOUS PATTERN: The Playground Seesaw (`295. Find Median from Data Stream`)

**Hard Boss Question:** Numbers arrive one by one forever. After EVERY number, instantly report the **MEDIAN (exact middle)**!

### The Analogy: Two Buckets on a Balanced Seesaw!
Split all numbers into two halves sitting on opposite ends of a seesaw:
* **Left Bucket (`small` = MAX-Heap):** Holds the **smaller half** of numbers. Its top peak is the **biggest of the smalls**!
* **Right Bucket (`large` = MIN-Heap):** Holds the **bigger half** of numbers. Its top peak is the **smallest of the larges**!

Keep the seesaw balanced (sizes equal, or Left has 1 extra):
* **Odd total count:** Median is sitting right on **Left's top peak**!
* **Even total count:** Median is the average of **Left's top peak & Right's top peak**!

```mermaid
flowchart LR
    Left["⚖️ LEFT: Max-Heap (Small Half)<br/>[ 1, 2, <b>3</b> ] ← Peak is <b>3</b>!"] --- Pivot["🎯 MEDIAN LIVES RIGHT HERE!<br/>Peak(3) &amp; Peak(5) → Avg = <b>4.0</b>!"] --- Right["⚖️ RIGHT: Min-Heap (Big Half)<br/>Peak is <b>5</b>! → [ <b>5</b>, 8, 9 ]"]
```

---

## 4. BONUS NAMED TRICK: K-Way Merge & Floyd's `heapify()`

* **K-Way Merge (`23. Merge K Sorted Lists`):** Imagine `K` sorted lunch lines. Put ONLY the **front person from each of the `K` lines** into a Min-Heap! Pull out the shortest person, and immediately invite the next person from *that same line* into the heap!
* **Floyd's Heap Construction (`heapq.heapify(arr)`):** Turning an existing array into a heap bottom-up takes only **$O(N)$** time (faster than pushing `N` items one by one, which takes $O(N \log N)$!).

---

## 5. WAIT! When Do You NOT Need a Heap? (Constraint Lock-In)

```mermaid
flowchart TD
    Q1{"Do you repeatedly need the<br/>MIN / MAX / TOP-K / MEDIAN as data streams in?"}
    Q1 -->|"YES!"| YesH["✅ USE A HEAP (Priority Queue)!"]
    Q1 -->|"NO"| Q2{"Are you trying to search for a RANDOM middle value<br/>(like 'does 42 exist inside')?"}
    Q2 -->|"YES"| NoH1["🛑 Heaps are TERRIBLE at searching middle values (O(N))!<br/>Use a <b>HashMap / HashSet</b> or <b>Binary Search</b>!"]
    Q2 -->|"NO (Static list, just need it sorted once)"| NoH2["🛑 Just call <code>arr.sort()</code> once! Simpler and super fast."]
```

---

## 6. Simple Python Code (Just Like the Stories)

### Pattern A: Tiny VIP Table (`215. Kth Largest Element`)
```python
import heapq

def find_kth_largest(nums: list[int], k: int) -> int:
    vip_table = []  # Min-Heap of size k

    for num in nums:
        heapq.heappush(vip_table, num)
        if len(vip_table) > k:
            heapq.heappop(vip_table)  # Bouncer kicks out the smallest!

    return vip_table[0]               # Smallest of top-K = Kth largest!
```

### Pattern B: Python Max-Heap Trick (`1046. Last Stone Weight`)
```python
import heapq

def last_stone_weight(stones: list[int]) -> int:
    # Flip signs to turn Python's Min-Heap into a Max-Heap!
    max_heap = [-s for s in stones]
    heapq.heapify(max_heap)  # O(N) Floyd's heapify!

    while len(max_heap) > 1:
        biggest = -heapq.heappop(max_heap)
        second = -heapq.heappop(max_heap)
        if biggest != second:
            heapq.heappush(max_heap, -(biggest - second))

    return -max_heap[0] if max_heap else 0
```

### Pattern C: Playground Seesaw (`295. Find Median from Data Stream`)
```python
import heapq

class MedianFinder:
    def __init__(self):
        self.small = []  # Max-Heap (store negatives!)
        self.large = []  # Min-Heap

    def addNum(self, num: int) -> None:
        heapq.heappush(self.small, -num)
        # Send biggest of small -> large so all small <= all large
        heapq.heappush(self.large, -heapq.heappop(self.small))
        # Keep small same size as large (or 1 bigger)
        if len(self.large) > len(self.small):
            heapq.heappush(self.small, -heapq.heappop(self.large))

    def findMedian(self) -> float:
        if len(self.small) > len(self.large):
            return float(-self.small[0])
        return (-self.small[0] + self.large[0]) / 2.0
```

---

## 7. Your Practice Ladder (Easy → Hard)

1. **1046. Last Stone Weight** (Easy) — *Max-Heap negative-sign trick*
2. **703. Kth Largest Element in a Stream** (Easy) — *Tiny VIP Table of size `k`*
3. **215. Kth Largest Element in an Array** (Medium) — *Classic Top-K Min-Heap*
4. **347. Top K Frequent Elements** (Medium — in `05-hashmap-frequency-map/`) — *Weighing scales + VIP Table!*
5. **973. K Closest Points to Origin** (Medium) — *K Smallest → Max-Heap of size `k`!*
6. **621. Task Scheduler** (Medium) — *Max-Heap + cooldown queue*
7. **23. Merge K Sorted Lists** (Hard) — *K-Way Merge lunch lines!*
8. **295. Find Median from Data Stream** (Hard) — *Playground Seesaw (Two Heaps)!*

---

## 8. Time & Space Explained Simply

<table>
  <thead>
    <tr>
      <th>Operation</th>
      <th>What It Means in Our ER Story</th>
      <th>Big-O Name</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>Peek at #1 patient (<code>heap[0]</code>)</b></td>
      <td>Look straight at the top of the pyramid!</td>
      <td><b><code>O(1)</code> Time</b></td>
    </tr>
    <tr>
      <td><b>Add or Remove 1 patient (<code>push</code> / <code>pop</code>)</b></td>
      <td>Bubble up or down the height of the pyramid (like Binary Search levels!).</td>
      <td><b><code>O(log N)</code> Time</b></td>
    </tr>
    <tr>
      <td><b>Tiny VIP Table of size <code>K</code> over <code>N</code> items</b></td>
      <td>Each of the <code>N</code> guests bubbles through a tiny pyramid of height <code>log K</code>.</td>
      <td><b><code>O(N log K)</code> Time, <code>O(K)</code> Space</b></td>
    </tr>
    <tr>
      <td><b>Floyd's <code>heapq.heapify(arr)</code></b></td>
      <td>Turns an existing array of <code>N</code> items into a heap in place!</td>
      <td><b><code>O(N)</code> Time</b></td>
    </tr>
  </tbody>
</table>