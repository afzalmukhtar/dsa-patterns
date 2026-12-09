# 11. Intervals

> **Think of it like this:** Intervals are just **time blocks on a daily calendar**. They look chaotic when jumbled up—so **ALWAYS sort them first**, then simply check if two neighboring blocks **bump into each other**!

---

## 1. Story 1: Sticky Notes on a School Schedule (`56. Merge Intervals`)

Imagine messy sticky notes showing when your friends want to use the Xbox:
`[8, 10]`, `[1, 3]`, `[2, 6]`, `[15, 18]`.

### The #1 Secret Rule of ALL Interval Problems:
**LINE THEM UP BY START TIME FIRST!**
Once sorted (`[1-3], [2-6], [8-10], [15-18]`), any overlapping blocks sit **right next to each other**!

```mermaid
flowchart LR
    Messy["😵 Messy Pile:<br/>[8-10], [1-3], [2-6], [15-18]"] -->|"Step 1: Sort by START time!"| Sorted["📅 Neat Timeline:<br/>[1-3]  [2-6]  [8-10]  [15-18]"]
    Sorted -->|"Step 2: Glue overlaps!<br/>Does 2 <= 3? YES!"| Merged["✅ Merged Blocks:<br/><b>[1-6]</b> ,  <b>[8-10]</b> ,  <b>[15-18]</b>"]
```

**The 1-Line Overlap Check:** Does `next_start <= current_end`?
* If **YES** → Glue them! New end = **`max(current_end, next_end)`** *(why `max`? Because `[2, 5]` fits completely inside `[1, 10]`!)*.
* If **NO** → Clean gap! Start a new block!

---

## 2. FAMOUS NAMED ALGORITHM #1: Activity Selection Algorithm (`435. Non-Overlapping Intervals`)

> **Why the name?** This is one of the most famous textbook Greedy algorithms in Computer Science! Given a list of activities with start and end times, pick the **MAXIMUM number of non-overlapping activities** you can attend.

### Story 2: Summer Camp Schedule (Sort by **END TIME**!)
Suppose you have 4 activities:
* Painting: `1:00 - 8:00` (super long!)
* Soccer: `1:00 - 3:00`
* Swimming: `3:00 - 5:00`
* Archery: `5:00 - 7:00`

If you sorted by **START time** and picked Painting (`1-8`), it eats your ENTIRE day (only 1 activity!).
Instead, **Activity Selection** always picks whichever activity **FINISHES EARLIEST (Sort by END TIME!)** — leaving the maximum free time for more activities (`Soccer -> Swimming -> Archery = 3 activities!`).

```mermaid
flowchart TD
    Q{"What is the Interval problem asking?"}
    Q -->|"Merge overlaps / Insert a meeting"| StartSort["📅 Sort by <b>START Time</b>"]
    Q -->|"Fit MAXIMUM non-overlapping meetings /<br/>Remove MINIMUM meetings / Shoot Balloons"| EndSort["🏁 <b>Activity Selection:</b><br/>Sort by <b>END Time</b>!"]
    Q -->|"Count PEAK simultaneous overlaps<br/>(Meeting Rooms / Planes in Sky)"| Sweep["🧹 <b>Sweep Line Algorithm:</b><br/>+1 at Start, -1 at End!"]
```

---

## 3. FAMOUS NAMED ALGORITHM #2: Sweep Line (Line Sweep) Algorithm (`253. Meeting Rooms II`)

> **Why the name?** Imagine a **vertical laser line sweeping smoothly from left to right across a clock**! Every time the laser crosses a **start edge**, click `+1`; every time it crosses an **end edge**, click `-1`!

### Story 3: Security Guard at the Front Door
Meetings are `[0, 30]`, `[5, 10]`, `[15, 20]`. How many rooms do we need at peak rush hour?
Stand at the door with a clicker:
* Meeting **starts** → click **`+1`** (room taken!).
* Meeting **ends** → click **`-1`** (room freed!).
* The **highest clicker count** ever reached is the minimum rooms needed!

<details>
  <summary><b>👆 Click here to watch the Sweep Line clicker on [0, 30], [5, 10], [15, 20]</b></summary>
  <br/>
  <table>
    <thead>
      <tr>
        <th>Clock Time</th>
        <th>Sweep Line Event</th>
        <th>Clicker (Active Rooms)</th>
        <th>Peak Rooms Needed</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><code>0:00</code></td>
        <td>🚪 Start (<code>+1</code>)</td>
        <td><code>1</code></td>
        <td><code>1</code></td>
      </tr>
      <tr>
        <td><code>5:00</code></td>
        <td>🚪 Start (<code>+1</code>)</td>
        <td><b><code>2</code></b></td>
        <td><b><code>2</code> 🏆</b></td>
      </tr>
      <tr>
        <td><code>10:00</code></td>
        <td>👋 End (<code>-1</code>)</td>
        <td><code>1</code></td>
        <td><code>2</code></td>
      </tr>
      <tr>
        <td><code>15:00</code></td>
        <td>🚪 Start (<code>+1</code>)</td>
        <td><code>2</code></td>
        <td><code>2</code></td>
      </tr>
      <tr>
        <td><code>20:00</code></td>
        <td>👋 End (<code>-1</code>)</td>
        <td><code>1</code></td>
        <td><code>2</code></td>
      </tr>
      <tr>
        <td><code>30:00</code></td>
        <td>👋 End (<code>-1</code>)</td>
        <td><code>0</code></td>
        <td><b><code>2</code> 🏆</b></td>
      </tr>
    </tbody>
  </table>
</details>

---

## 4. WAIT! Watch Out for These 2 Classic Traps (Constraint Lock-In)

1. **Does Touching Count as Overlapping? (`[1, 3]` and `[3, 5]`)**
   * **Merge Intervals:** `[1, 3]` and `[3, 5]` **DO merge** (`<=`) into `[1, 5]`.
   * **Meeting Rooms / Activity Selection:** Ending at `3:00` and starting at `3:00` **DO NOT clash** (`<`) — reuse the room!
   * *Bonus Sweep Line Tie-Breaker:* If a meeting ends at `3:00` and another starts at `3:00`, process the **`-1` (END) BEFORE the `+1` (START)**!
2. **Is the Input ALREADY Sorted?** (`57. Insert Interval`)
   * Don't waste time re-sorting! Just scan once in `O(N)`.

---

## 5. Simple Python Code (Just Like the Stories)

### Pattern A: Sticky Note Merger (`56. Merge Intervals`)
```python
def merge_intervals(intervals: list[list[int]]) -> list[list[int]]:
    intervals.sort(key=lambda x: x[0])
    merged = [intervals[0]]

    for start, end in intervals[1:]:
        if start <= merged[-1][1]:
            merged[-1][1] = max(merged[-1][1], end)
        else:
            merged.append([start, end])

    return merged
```

### Pattern B: Activity Selection (`435. Non-Overlapping Intervals`)
```python
def erase_overlap_intervals(intervals: list[list[int]]) -> int:
    intervals.sort(key=lambda x: x[1])  # Sort by END time!
    removals = 0
    prev_end = float("-inf")

    for start, end in intervals:
        if start >= prev_end:
            prev_end = end              # Fits! Keep it!
        else:
            removals += 1               # Clashes! Drop it!

    return removals
```

### Pattern C: Sweep Line Algorithm (`253. Meeting Rooms II`)
```python
def min_meeting_rooms(intervals: list[list[int]]) -> int:
    events = []
    for start, end in intervals:
        events.append((start, +1))      # Someone walks in
        events.append((end, -1))        # Someone leaves

    # Sort by time; ties put -1 (leaving) BEFORE +1 (entering)!
    events.sort()

    active = best = 0
    for time, delta in events:
        active += delta
        best = max(best, active)

    return best
```

---

## 6. Your Practice Ladder (Easy → Hard)

1. **252. Meeting Rooms** (Easy) — *Sort by start time; check if any two collide*
2. **56. Merge Intervals** (Medium) — *Sticky Note Merger*
3. **57. Insert Interval** (Medium) — *Already sorted! Skip left, merge middle, attach right*
4. **435. Non-Overlapping Intervals** (Medium) — **Activity Selection Algorithm!**
5. **452. Minimum Number of Arrows to Burst Balloons** (Medium) — *Activity Selection in disguise!*
6. **253. Meeting Rooms II** (Medium) — **Sweep Line Algorithm!**
7. **986. Interval List Intersections** (Medium) — *Two pointers walking two sorted timelines*

---

## 7. Time & Space Explained Simply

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
      <td><b>Sorting the sticky notes / Sweep Line events</b></td>
      <td>Lining up <code>N</code> messy notes by time is the main work.</td>
      <td><b><code>O(N log N)</code> Time</b></td>
    </tr>
    <tr>
      <td><b>Walking across the sorted timeline</b></td>
      <td>One clean sweep across all <code>N</code> items.</td>
      <td><b><code>O(N)</code> Time</b> (Total stays <code>O(N log N)</code>)</td>
    </tr>
    <tr>
      <td><b>Holding the merged board / events</b></td>
      <td>Up to <code>N</code> blocks or <code>2N</code> events stored.</td>
      <td><b><code>O(N)</code> Space</b></td>
    </tr>
  </tbody>
</table>