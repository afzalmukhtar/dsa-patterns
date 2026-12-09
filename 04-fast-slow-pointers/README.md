# 04. Fast & Slow Pointers (Floyd's Tortoise & Hare)

> **Think of it like this:** Send two runners down the same chain—one walking **1 step** at a time (Tortoise) and one sprinting **2 steps** at a time (Hare). Just by watching **where they land or collide**, you can spot hidden loops and find the exact middle without ever counting the length!

---

## 1. FAMOUS NAMED ALGORITHM: Floyd's Cycle-Finding Algorithm

> **Why the name?** Computer scientist **Robert Floyd** formalized this famous **"Tortoise and Hare"** trick in the 1960s! It detects loops in a linked list (and even finds the exact doorway where the loop starts!) using **ZERO extra memory**!

### Story 1: The Race Track Loop Detector (`141. Linked List Cycle`)
Imagine a treasure hunt where each clue points to the next clue (`1 -> 2 -> 3 -> 4`). You worry a prankster wired the clues into an **infinite circle**!

Put **🐢 Tortoise (`slow`, 1 step)** and **🐇 Hare (`fast`, 2 steps)** at the start:
* **Straight Road:** 🐇 Hare hits the dead end (`None`) first → **"No loop!"**
* **Circular Track:** Inside the loop, 🐇 Hare closes the gap behind 🐢 Tortoise by **1 step every turn** (`2 - 1 = 1`), so it can NEVER jump over 🐢 Tortoise—**BAM! Collision!**

```mermaid
flowchart LR
    subgraph Straight["Case A: Straight Road (No Cycle)"]
        direction LR
        S1["1"] --> S2["2"] --> S3["3"] --> S4["4"] --> End["🛑 Dead End (None)<br/>🐇 Hare finishes first!"]
    end

    subgraph Loop["Case B: Circular Track (Floyd's Cycle!)"]
        direction LR
        L1["1"] --> L2["<b>2 (Gate!)</b>"] --> L3["3"] --> L4["4"]
        L4 -->|"Loops back!"| L2
    end
```

---

## 2. Story 2: Finding the Exact Halfway Point (`876. Middle of Linked List`)

How do you stand on the **EXACT MIDDLE** of `1 -> 2 -> 3 -> 4 -> 5` in **one single walk**?
* 🐇 Hare runs at **2x speed** (reaches **100%** — the finish line).
* 🐢 Tortoise walks at **1x speed** — so at that exact moment, 🐢 Tortoise MUST be at **50% (the exact middle!)**!

```mermaid
flowchart LR
    N1["1"] --> N2["2"] --> N3["<b>3</b><br/>🐢 Tortoise<br/>(50% = Middle!)"] --> N4["4"] --> N5["<b>5</b><br/>🐇 Hare<br/>(100% = Finish!)"]
```

---

## 3. WHY Does Floyd's Phase 2 Magic Work? (`142` & `287`)

Remember the Phase 2 magic trick for finding the **exact entrance gate** of a loop?
1. **Phase 1:** Run 🐢 Slow (1 step) and 🐇 Fast (2 steps) until they collide inside the loop.
2. **Phase 2:** Put **🐢 Slow back at Start (`head`)**, leave **🐇 Fast at the collision spot**, and have **BOTH walk 1 step at a time**. They ALWAYS meet at the **exact entrance gate**!

### The Super-Simple Kid-Friendly Reason WHY!
Split the track into 3 pieces:
* **`Runway` ($A$):** Straight path from Start to the Entrance Gate.
* **`Half-Lap` ($B$):** From the Gate to the Collision spot.
* **`Rest of Loop` ($C$):** From the Collision spot back around to the Gate!

```mermaid
flowchart LR
    Start["🏁 Start"] -->|"Runway = A steps"| Gate["🚪 Gate"]
    Gate -->|"B steps"| Meet["💥 Collision"]
    Meet -->|"C steps (back to Gate!)"| Gate
```

When they collide:
* 🐢 Tortoise walked: $A + B$
* 🐇 Hare walked TWICE as far: $2(A + B)$
* But 🐇 Hare also walked the exact same $A + B$ **PLUS** one extra full lap ($B + C$)!
* Set them equal: $2A + 2B = A + 2B + C$ → Cross out $A + 2B$ from both sides → **$A = C$!!**

**BOOM!** The distance from **Start to Gate ($A$)** is **EXACTLY EQUAL** to the distance from **Collision to Gate ($C$)**! That's why walking 1 step from Start and 1 step from Collision makes them bump noses right at the Gate!

<details>
  <summary><b>👆 Click here to watch Phase 1 & Phase 2 on 1 -> 2 -> 3 -> 4 -> (back to 2)</b></summary>
  <br/>
  <table>
    <thead>
      <tr>
        <th>Phase &amp; Step</th>
        <th>🐢 Slow</th>
        <th>🐇 Fast</th>
        <th>What Happened?</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b>Phase 1 - Start</b></td>
        <td><code>1</code></td>
        <td><code>1</code></td>
        <td>Both at starting line</td>
      </tr>
      <tr>
        <td><b>Phase 1 - Turn 1</b></td>
        <td><code>2</code></td>
        <td><code>3</code></td>
        <td>Slow +1, Fast +2</td>
      </tr>
      <tr>
        <td><b>Phase 1 - Turn 2</b></td>
        <td><code>3</code></td>
        <td><code>2</code></td>
        <td>Fast looped 4 → 2</td>
      </tr>
      <tr>
        <td><b>Phase 1 - Turn 3</b></td>
        <td><code>4</code></td>
        <td><code>4</code></td>
        <td>💥 <b>COLLISION at 4!</b> Start Phase 2!</td>
      </tr>
      <tr>
        <td><b>Phase 2 - Reset</b></td>
        <td><code>1</code> (Reset!)</td>
        <td><code>4</code> (Stays!)</td>
        <td>Now BOTH walk 1 step at a time!</td>
      </tr>
      <tr>
        <td><b>Phase 2 - Step 1</b></td>
        <td><b><code>2</code></b></td>
        <td><b><code>2</code></b></td>
        <td>🎉 <b>MET AT GATE #2!</b></td>
      </tr>
    </tbody>
  </table>
  <p><b>Hidden Bonus (<code>287. Find the Duplicate Number</code>):</b> In an array like <code>[1, 3, 4, 2, 2]</code>, treat every number as an arrow pointing to that index (<code>0 -> 1 -> 3 -> 2 -> 4 -> 2...</code>). Two spots pointing to the same index create a loop — and <b>Floyd's Gate IS the duplicate number!</b></p>
</details>

---

## 4. WAIT! When Do You NOT Need Fast & Slow Pointers? (Constraint Lock-In)

```mermaid
flowchart TD
    Q1{"Are you walking a LINKED LIST<br/>(or an index-jump chain with O(1) space required)?"}
    Q1 -->|"YES!"| YesFS["✅ USE FLOYD'S FAST & SLOW POINTERS!<br/>Zero extra memory needed!"]
    Q1 -->|"NO (Normal Array / List)"| NoFS["🛑 Just use math!<br/>Middle of an array is simply arr[len(arr) // 2]!<br/>Duplicates? Use a HashSet unless O(1) space is forced!"]
```

---

## 5. Simple Python Code (Just Like the Stories)

### Pattern A: Find the Middle Node (`876`)
```python
def middle_node(head):
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
    return slow
```

### Pattern B: Floyd's Cycle Detection & Gate Finder (`141` & `142`)
```python
def detect_cycle_start(head):
    slow = fast = head

    # Phase 1: Wait for collision inside loop
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow == fast:
            # Phase 2: Reset slow to head; both walk 1 step at a time!
            slow = head
            while slow != fast:
                slow = slow.next
                fast = fast.next
            return slow  # Exact entrance gate!

    return None
```

> **Top Beginner Bug:** Always write `while fast and fast.next:` (check BOTH!). Otherwise `fast.next.next` will crash at the end of the list!

---

## 6. Your Practice Ladder (Easy → Hard)

1. [876. Middle of the Linked List](./problems/876-middle-of-the-linked-list.md) — *🐇 hits 100%, 🐢 lands on 50%*
2. [141. Linked List Cycle](./problems/141-linked-list-cycle.md) — *Floyd's Phase 1: Does 🐇 collide with 🐢?*
3. [142. Linked List Cycle II](./problems/142-linked-list-cycle-ii.md) — *Floyd's Phase 2: Reset one runner to find the gate*
4. [287. Find the Duplicate Number](./problems/287-find-the-duplicate-number.md) — *Floyd's algorithm disguised inside an array!*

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
      <td><b>Finding the middle / loop / gate</b></td>
      <td>🐇 Hare closes the gap by 1 step every turn, colliding within 1 lap around the <code>N</code> nodes!</td>
      <td><b><code>O(N)</code> Time</b></td>
    </tr>
    <tr>
      <td><b>Extra memory used</b></td>
      <td><b>ZERO breadcrumbs or crates!</b> Only 2 runners (<code>slow</code> and <code>fast</code>)!</td>
      <td><b><code>O(1)</code> Space</b></td>
    </tr>
  </tbody>
</table>