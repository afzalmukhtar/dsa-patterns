# 11. Intervals

> **Think of it like this:** Intervals are just **time blocks on a daily calendar**. They look chaotic when jumbled up—so **ALWAYS sort them first**, then simply check if two neighboring blocks **bump into each other**!

---

## 1. Story 1: Sticky Notes on a School Schedule (Merge Intervals)

Imagine your desk has messy sticky notes showing when your friends want to use the Xbox:
* Note A: `8:00 - 10:00`
* Note B: `1:00 - 3:00`
* Note C: `2:00 - 6:00`
* Note D: `15:00 - 18:00`

Your mom asks: **"Combine any overlapping times so I can see the solid chunks of time the Xbox is busy!"**

### The #1 Secret Rule of ALL Interval Problems:
**LINE THEM UP BY START TIME FIRST!**
Once sorted (`[1-3], [2-6], [8-10], [15-18]`), any two meetings that overlap are guaranteed to sit **right next to each other**!

```mermaid
flowchart LR
    Messy["😵 Messy Pile:<br/>[8-10], [1-3], [2-6], [15-18]"] -->|"Step 1: Sort by START time!"| Sorted["📅 Neat Timeline:<br/>[1-3]  [2-6]  [8-10]  [15-18]"]
    Sorted -->|"Step 2: Glue overlaps!<br/>Does 2 <= 3? YES!"| Merged["✅ Merged Blocks:<br/><b>[1-6]</b> ,  <b>[8-10]</b> ,  <b>[15-18]</b>"]
```

### How to Tell if Two Blocks Bump Into Each Other (The 1-Line Check!)
Suppose your current merged block is `[1, 3]` and the next block is `[2, 6]`.
Ask ONE tiny question:
> **"Does the next block START before (or right when) my current block ENDS?"** (`next_start <= current_end`)

* `2 <= 3` → **YES! Overlap!** Glue them together! The new end becomes **`max(current_end, next_end)`** (`max(3, 6) = 6`)!
  *(Why `max`? Imagine `[1, 10]` followed by `[2, 5]` — the tiny meeting `[2, 5]` sits completely INSIDE `[1, 10]`, so the end must stay `10`, not shrink to `5`!)*
* `8 <= 6` → **NO! Clean gap!** Start a brand-new block `[8, 10]`!

---

## 2. Story 2: Picking the Most Fun Classes in One Day (Non-Overlapping Intervals)

Now flip the question!
Suppose it's Summer Camp and you want to attend **as many activities as possible**, and you can only be in **one activity at a time**:
* 🎨 Painting: `1:00 - 8:00` (super long!)
* ⚽ Soccer: `1:00 - 3:00`
* 🏊 Swimming: `3:00 - 5:00`
* 🏹 Archery: `5:00 - 7:00`

If you sorted by **START time** and picked 🎨 Painting (`1:00 - 8:00`), it would hog your ENTIRE day—you only get **1 activity**!

### The Smart Way: Sort by **END TIME** (Finish Earliest!)
Pick whichever activity **finishes the earliest**! Why? Because finishing early frees up the rest of the day for MORE activities!
* Pick ⚽ Soccer (`1-3`) → finishes at `3`!
* Next earliest that starts at/after `3`? 🏊 Swimming (`3-5`) → finishes at `5`!
* Next earliest that starts at/after `5`? 🏹 Archery (`5-7`) → **3 activities instead of 1!**

```mermaid
flowchart TD
    Q{"What is the Interval problem asking?"}
    Q -->|"Merge overlaps / Insert a meeting /<br/>Count simultaneous rooms"| StartSort["📅 Sort by <b>START Time</b>"]
    Q -->|"Fit MAXIMUM non-overlapping meetings /<br/>Remove MINIMUM meetings"| EndSort["🏁 Sort by <b>END Time</b><br/>(Finish earliest to leave max room!)"]
```

---

## 3. Let's Solve 3 Real Problems Together (Interactive!)

### Problem 1 (Medium Classic): Merge Intervals
**Question:** Merge `[[8, 10], [1, 3], [2, 6], [15, 18]]`.

<details>
  <summary><b>👆 Click here to walk across the sorted timeline</b></summary>
  <br/>
  <p><b>First, sort by start time:</b> <code>[[1, 3], [2, 6], [8, 10], [15, 18]]</code></p>
  <table>
    <thead>
      <tr>
        <th>Next Sticky Note</th>
        <th>Last Merged Block</th>
        <th>Overlap Check (<code>next_start &lt;= last_end</code>)</th>
        <th>Merged List So Far</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><code>[1, 3]</code></td>
        <td>(Empty)</td>
        <td>First note! Put it on the board.</td>
        <td><code>[[1, 3]]</code></td>
      </tr>
      <tr>
        <td><code>[2, 6]</code></td>
        <td><code>[1, 3]</code></td>
        <td><code>2 &lt;= 3</code> → ✅ <b>Overlap!</b> End becomes <code>max(3, 6) = 6</code></td>
        <td><code>[[1, 6]]</code></td>
      </tr>
      <tr>
        <td><code>[8, 10]</code></td>
        <td><code>[1, 6]</code></td>
        <td><code>8 &lt;= 6</code> → ❌ Gap! Add as new block.</td>
        <td><code>[[1, 6], [8, 10]]</code></td>
      </tr>
      <tr>
        <td><code>[15, 18]</code></td>
        <td><code>[8, 10]</code></td>
        <td><code>15 &lt;= 10</code> → ❌ Gap! Add as new block.</td>
        <td><b><code>[[1, 6], [8, 10], [15, 18]]</code> 🏆</b></td>
      </tr>
    </tbody>
  </table>
</details>

---

### Problem 2 (Medium): How Many Meeting Rooms Do We Need? (The Door Counter Trick!)
**Question:** Meetings are `[0, 30]`, `[5, 10]`, `[15, 20]`. What is the **minimum number of rooms** needed so nobody waits?

**The Simple Analogy (Security Guard at the Front Door):**
Forget pairing start and end together! Just stand at the front door with a clicker counter:
* Whenever ANY meeting **starts**, click **`+1`** (someone walked in!).
* Whenever ANY meeting **ends**, click **`-1`** (a room just emptied!).
* The **highest number** your clicker ever shows is the number of rooms you need!

<details>
  <summary><b>👆 Click here to watch the Security Guard's clicker</b></summary>
  <br/>
  <table>
    <thead>
      <tr>
        <th>Clock Time</th>
        <th>Door Event</th>
        <th>Clicker (Rooms Busy Now)</th>
        <th>Peak Rooms Needed</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><code>0:00</code></td>
        <td>🚪 Meeting starts (<code>+1</code>)</td>
        <td><code>1</code></td>
        <td><code>1</code></td>
      </tr>
      <tr>
        <td><code>5:00</code></td>
        <td>🚪 Meeting starts (<code>+1</code>)</td>
        <td><b><code>2</code></b></td>
        <td><b><code>2</code> 🏆</b></td>
      </tr>
      <tr>
        <td><code>10:00</code></td>
        <td>👋 Meeting ends (<code>-1</code>)</td>
        <td><code>1</code></td>
        <td><code>2</code></td>
      </tr>
      <tr>
        <td><code>15:00</code></td>
        <td>🚪 Meeting starts (<code>+1</code>)</td>
        <td><code>2</code></td>
        <td><code>2</code></td>
      </tr>
      <tr>
        <td><code>20:00</code></td>
        <td>👋 Meeting ends (<code>-1</code>)</td>
        <td><code>1</code></td>
        <td><code>2</code></td>
      </tr>
      <tr>
        <td><code>30:00</code></td>
        <td>👋 Meeting ends (<code>-1</code>)</td>
        <td><code>0</code></td>
        <td><b><code>2</code> 🏆</b></td>
      </tr>
    </tbody>
  </table>
</details>

---

### Problem 3 (Easy): Can One Person Attend ALL Meetings?
**Question:** Given `[[0, 30], [5, 10], [15, 20]]`, can one person attend every meeting?

**Super Simple Check:** Sort by start time. If ANY meeting starts before the previous one ends (`next_start < prev_end`), return `False`! Here `5 < 30`, so **False** (you can't be in two places at once!).

---

## 4. WAIT! Watch Out for These 2 Classic Traps (Constraint Lock-In)

1. **Trap 1 — Does Touching Count as Overlapping? (`[1, 3]` and `[3, 5]`)**
   * For **Merge Intervals**: `[1, 3]` and `[3, 5]` touch at `3`, so they **DO merge** (`<=`) into `[1, 5]`.
   * For **Meeting Rooms**: A meeting ending at `3:00` and the next starting at `3:00` **DO NOT overlap** (`<`) — you can reuse the exact same room!
   * *Always read the problem's touching rule!*
2. **Trap 2 — Is the Input ALREADY Sorted?**
   * In `Insert Interval` (`57`), the problem **gives you already-sorted intervals!** Don't re-sort them — just scan once in `O(N)`!

<details>
  <summary><b>🧠 Mini Quiz: Start-Time Sort, End-Time Sort, or Door Counter? (Click to check!)</b></summary>
  <br/>
  <table>
    <thead>
      <tr>
        <th>Problem Clue</th>
        <th>Best Strategy</th>
        <th>Why?</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>"Combine all overlapping time ranges"</td>
        <td><b>Sort by Start Time</b></td>
        <td>Overlapping blocks become immediate neighbors!</td>
      </tr>
      <tr>
        <td>"Remove the <b>minimum</b> intervals so the rest don't overlap"</td>
        <td><b>Sort by End Time</b></td>
        <td>Keep the earliest-finishing ones to maximize how many fit!</td>
      </tr>
      <tr>
        <td>"Find the <b>maximum</b> number of planes in the sky at once"</td>
        <td><b>Door Counter (+1 start / -1 end)</b></td>
        <td>Same exact story as Meeting Rooms!</td>
      </tr>
    </tbody>
  </table>
</details>

---

## 5. Simple Python Code (Just Like the Stories)

### Pattern A: Sticky Note Merger (`56. Merge Intervals`)
```python
def merge_intervals(intervals: list[list[int]]) -> list[list[int]]:
    intervals.sort(key=lambda x: x[0])  # Step 1: Line up by START time!
    merged = [intervals[0]]

    for start, end in intervals[1:]:
        last_end = merged[-1][1]

        if start <= last_end:                           # Overlap!
            merged[-1][1] = max(last_end, end)          # Glue together!
        else:
            merged.append([start, end])                 # Clean gap -> new block

    return merged
```

### Pattern B: Earliest-Finish Picker (`435. Non-Overlapping Intervals`)
```python
def erase_overlap_intervals(intervals: list[list[int]]) -> int:
    intervals.sort(key=lambda x: x[1])  # Sort by END time!
    removals = 0
    prev_end = float("-inf")

    for start, end in intervals:
        if start >= prev_end:
            prev_end = end              # Fits! Keep this activity!
        else:
            removals += 1               # Clashes! Drop it!

    return removals
```

### Pattern C: Front-Door Clicker (`253. Meeting Rooms II`)
```python
def min_meeting_rooms(intervals: list[list[int]]) -> int:
    starts = sorted(i[0] for i in intervals)
    ends = sorted(i[1] for i in intervals)

    rooms = 0
    best = 0
    e = 0

    for s in range(len(starts)):
        if starts[s] < ends[e]:
            rooms += 1                  # Someone walked in before a room freed up
            best = max(best, rooms)
        else:
            e += 1                      # A room freed up right on time — reuse it!

    return best
```

---

## 6. Your Practice Ladder (Easy → Hard)

*(Ready for you to add to `11-intervals/problems/` in this exact order!)*

1. **252. Meeting Rooms** (Easy) — *Sort by start time; check if any two collide*
2. **56. Merge Intervals** (Medium) — *The Sticky Note Merger classic*
3. **57. Insert Interval** (Medium) — *Already sorted! Skip left, merge middle, attach right*
4. **435. Non-Overlapping Intervals** (Medium) — *Sort by END time (Summer Camp story)*
5. **452. Minimum Number of Arrows to Burst Balloons** (Medium) — *Identical to Non-Overlapping Intervals!*
6. **253. Meeting Rooms II** (Medium) — *The Front-Door Clicker (`+1` start / `-1` end)*
7. **986. Interval List Intersections** (Medium) — *Two pointers walking two sorted timelines*

---

## 7. Time & Space Explained Simply

Let's connect the official Big-O names straight back to our **Sticky Notes** story:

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
      <td><b>Sorting the messy sticky notes first</b></td>
      <td>Lining up <code>N</code> messy notes by start/end time is the main work.</td>
      <td><b><code>O(N log N)</code> Time</b></td>
    </tr>
    <tr>
      <td><b>Gluing overlaps in one walk</b></td>
      <td>Walking across the sorted timeline takes only <code>N</code> steps (faster than sorting!).</td>
      <td><b><code>O(N)</code> Time</b> (Total stays <code>O(N log N)</code>)</td>
    </tr>
    <tr>
      <td><b>Holding the merged board</b></td>
      <td>In the worst case (zero overlaps), you keep all <code>N</code> blocks.</td>
      <td><b><code>O(N)</code> Space</b></td>
    </tr>
  </tbody>
</table>