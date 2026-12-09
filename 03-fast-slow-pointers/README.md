# 03. Fast & Slow Pointers (Tortoise & Hare)

> **Think of it like this:** Send two runners down the same chain—one walking **1 step** at a time (🐢 Tortoise) and one sprinting **2 steps** at a time (🐇 Hare). Just by watching **where they land or collide**, you can spot hidden loops and find the exact middle without ever counting the length!

---

## 1. Story 1: The Race Track Loop Detector (Cycle Detection)

Imagine you are playing a treasure hunt where every clue points to the next clue—like a chain of linked nodes (`A -> B -> C -> D`).
You can't see the whole map from above! You are worried a prankster wired the clues into an **infinite circle** so you'll walk forever!

How do you check for a loop **without** dropping breadcrumbs (a HashMap) at every single spot?

Put **🐢 Tortoise** (moves **1 step**) and **🐇 Hare** (moves **2 steps**) at the starting line!

### Case A: It is a Straight Road (No Loop)
🐇 Hare sprints twice as fast, hits the **dead end (`None`)**, and shouts: **"No loop here!"**

### Case B: It Loops Back Into a Circle!
🐇 Hare enters the circle first and starts running laps. Soon 🐢 Tortoise enters the circle too.
Every single turn, 🐇 Hare closes the gap behind 🐢 Tortoise by **1 step** (`2 - 1 = 1`), so 🐇 Hare can **NEVER jump over** 🐢 Tortoise!
Eventually, **BAM!** 🐇 Hare catches up and lands on the **exact same spot** as 🐢 Tortoise!

```mermaid
flowchart LR
    subgraph Straight["Case A: Straight Road (No Cycle)"]
        direction LR
        S1["1"] --> S2["2"] --> S3["3"] --> S4["4"] --> End["🛑 Dead End (None)<br/>🐇 Hare hits end first!"]
    end

    subgraph Loop["Case B: Circular Track (Cycle!)"]
        direction LR
        L1["1"] --> L2["2"] --> L3["3"] --> L4["4"]
        L4 -->|"Loops back!"| L2
    end
```

---

## 2. Story 2: Finding the Exact Halfway Point (Without Counting!)

Now suppose you have a straight chain of clues (`1 -> 2 -> 3 -> 4 -> 5`) and someone says:
**"Stand on the EXACT MIDDLE clue — and you are only allowed to walk down the chain ONCE!"**

Think about speed!
* 🐇 Hare runs at **2 miles per hour**.
* 🐢 Tortoise walks at **1 mile per hour** (exactly **HALF** as fast!).

So the exact moment 🐇 Hare reaches **100%** (the finish line), where MUST 🐢 Tortoise be?
**At 50% — the EXACT MIDDLE!**

```mermaid
flowchart LR
    N1["1"] --> N2["2"] --> N3["<b>3</b><br/>🐢 Tortoise<br/>(50% = Middle!)"] --> N4["4"] --> N5["<b>5</b><br/>🐇 Hare<br/>(100% = Finish!)"]
```

---

## 3. Let's Solve 3 Real Problems Together (Interactive!)

### Problem 1 (Easy): Find the Middle of `1 -> 2 -> 3 -> 4 -> 5`
**Question:** Watch 🐢 Tortoise (1 step) and 🐇 Hare (2 steps) start at node `1`.

<details>
  <summary><b>👆 Click here to watch the race step by step</b></summary>
  <br/>
  <table>
    <thead>
      <tr>
        <th>Turn</th>
        <th>🐢 Slow (1 step)</th>
        <th>🐇 Fast (2 steps)</th>
        <th>Did Fast Hit the End?</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b>Start</b></td>
        <td><code>1</code></td>
        <td><code>1</code></td>
        <td>No</td>
      </tr>
      <tr>
        <td><b>Turn 1</b></td>
        <td><code>2</code></td>
        <td><code>3</code></td>
        <td>No</td>
      </tr>
      <tr>
        <td><b>Turn 2</b></td>
        <td><code>3</code></td>
        <td><code>5</code></td>
        <td>✅ <b>YES!</b> <code>fast.next</code> is <code>None</code>! Stop!</td>
      </tr>
    </tbody>
  </table>
  <p>Look where 🐢 Slow stopped: <b>Node <code>3</code></b> — the exact middle! 🏆</p>
</details>

---

### Problem 2 (Easy): Does `1 -> 2 -> 3 -> 4 -> (back to 2)` Have a Loop?
**Question:** Both start at `1`. Watch 🐇 Hare catch 🐢 Tortoise!

<details>
  <summary><b>👆 Click here to watch the collision inside the loop</b></summary>
  <br/>
  <table>
    <thead>
      <tr>
        <th>Turn</th>
        <th>🐢 Slow (1 step)</th>
        <th>🐇 Fast (2 steps)</th>
        <th>Same Spot?</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b>Start</b></td>
        <td><code>1</code></td>
        <td><code>1</code></td>
        <td>(Just starting)</td>
      </tr>
      <tr>
        <td><b>Turn 1</b></td>
        <td><code>2</code></td>
        <td><code>3</code></td>
        <td>No</td>
      </tr>
      <tr>
        <td><b>Turn 2</b></td>
        <td><code>3</code></td>
        <td><code>2</code> (4 → 2)</td>
        <td>No</td>
      </tr>
      <tr>
        <td><b>Turn 3</b></td>
        <td><code>4</code></td>
        <td><code>4</code> (2 → 3 → 4)</td>
        <td>💥 <b>COLLISION! Loop proven!</b></td>
      </tr>
    </tbody>
  </table>
</details>

---

### Problem 3 (Medium Magic Trick): Find the EXACT Entrance Gate of the Loop! (`142` & `287`)
**Question:** You proved there's a loop (they collided at node `4`). Now find **node `2`** — the exact doorway where the loop begins!

**The Magic 2-Phase Rule (Floyd's Algorithm):**
1. **Phase 1:** Run 🐢 Slow (1 step) and 🐇 Fast (2 steps) until they collide inside the loop.
2. **Phase 2:** Put **🐢 Slow back at the very Start (`head`)**, leave **🐇 Fast at the collision spot**, and now have **BOTH walk at the SAME slow speed (1 step at a time)**!
3. The spot where they bump into each other next is **GUARANTEED to be the exact entrance gate of the loop!**

<details>
  <summary><b>👆 Click here to watch Phase 2 find Gate #2 on 1 -> 2 -> 3 -> 4 -> (back to 2)</b></summary>
  <br/>
  <table>
    <thead>
      <tr>
        <th>Phase 2 Step</th>
        <th>Runner A (Reset to Start, 1 step)</th>
        <th>Runner B (From Collision <code>4</code>, 1 step)</th>
        <th>Met?</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b>Start Phase 2</b></td>
        <td><code>1</code></td>
        <td><code>4</code></td>
        <td>No</td>
      </tr>
      <tr>
        <td><b>Step 1</b></td>
        <td><code>2</code></td>
        <td><code>2</code> (4 → 2)</td>
        <td>🎉 <b>MET AT NODE 2! That is the exact entrance!</b></td>
      </tr>
    </tbody>
  </table>
  <p><b>Bonus Secret (<code>287. Find the Duplicate Number</code>):</b> Even an array like <code>[1, 3, 4, 2, 2]</code> can be walked like a linked list by treating each value as "jump to that index"! Two spots jumping to the same index = a <b>loop entrance</b> = the duplicate number!</p>
</details>

---

## 4. WAIT! When Do You NOT Need Fast & Slow Pointers? (Constraint Lock-In)

Don't use Tortoise & Hare when you already have instant random jumps!

```mermaid
flowchart TD
    Q1{"Are you walking a LINKED LIST<br/>(or an index-jump chain where you can't use extra memory)?"}
    Q1 -->|"YES!"| YesFS["✅ USE FAST & SLOW POINTERS!<br/>Zero extra memory needed!"]
    Q1 -->|"NO (Normal Array / List)"| NoFS["🛑 Just use math!<br/>Middle of an array is simply arr[len(arr) // 2]!<br/>Duplicates? Use a HashMap/Set (unless O(1) space is forced)!"]
```

<details>
  <summary><b>🧠 Mini Quiz: Fast & Slow Pointers or Not? (Click to check!)</b></summary>
  <br/>
  <table>
    <thead>
      <tr>
        <th>Problem Clue</th>
        <th>Use Fast & Slow?</th>
        <th>Why?</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>"Find the middle node of a <b>Linked List</b>"</td>
        <td>✅ <b>YES</b></td>
        <td>Linked lists don't know their own length — 🐇 Hare at 100% puts 🐢 Tortoise at 50%!</td>
      </tr>
      <tr>
        <td>"Detect if a Linked List has a <b>cycle</b> using <b>O(1) memory</b>"</td>
        <td>✅ <b>YES</b></td>
        <td>You aren't allowed to use a HashSet of visited nodes, so Tortoise & Hare is the hero!</td>
      </tr>
      <tr>
        <td>"Find the middle element of a normal Python <b>array</b>"</td>
        <td>❌ <b>NO</b></td>
        <td>Just grab <code>nums[len(nums) // 2]</code> in 1 step!</td>
      </tr>
      <tr>
        <td>"Find duplicate in array <code>[1..n]</code> without modifying it and using <b>O(1) extra space</b>"</td>
        <td>✅ <b>YES</b></td>
        <td>Array values point to indices like a linked list — the duplicate is the loop gate!</td>
      </tr>
    </tbody>
  </table>
</details>

---

## 5. Simple Python Code (Just Like the Stories)

### Pattern A: Find the Middle Node (`876`)
```python
def middle_node(head):
    slow = head
    fast = head

    # Keep going as long as Hare has 2 safe steps ahead!
    while fast and fast.next:
        slow = slow.next          # 🐢 1 step
        fast = fast.next.next     # 🐇 2 steps

    return slow  # 🐢 is standing at 50%!
```

### Pattern B: Detect a Loop (`141`)
```python
def has_cycle(head) -> bool:
    slow = head
    fast = head

    while fast and fast.next:
        slow = slow.next          # 🐢 1 step
        fast = fast.next.next     # 🐇 2 steps
        if slow == fast:          # 💥 Collision!
            return True

    return False  # 🐇 reached the dead end!
```

### Pattern C: Find the Exact Entrance Gate of the Loop (`142`)
```python
def detect_cycle_start(head):
    slow = head
    fast = head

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
            return slow  # Exact loop entrance!

    return None
```

> ⚠️ **Top Beginner Bug:** Always write `while fast and fast.next:` (check BOTH!). If `fast` is at the very last node, `fast.next` is `None`, so trying `fast.next.next` will crash!

---

## 6. Your Practice Ladder (Easy → Hard)

1. [876. Middle of the Linked List](./problems/876-middle-of-the-linked-list.md) — *🐇 hits 100%, 🐢 lands on 50%*
2. [141. Linked List Cycle](./problems/141-linked-list-cycle.md) — *Does 🐇 collide with 🐢?*
3. [142. Linked List Cycle II](./problems/142-linked-list-cycle-ii.md) — *Phase 2: Reset one runner to find the gate*
4. [287. Find the Duplicate Number](./problems/287-find-the-duplicate-number.md) — *Hidden linked list disguised inside an array!*

---

## 7. Time & Space Explained Simply

Let's connect the official Big-O names straight back to our **Tortoise & Hare** race:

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
      <td><b>Finding the middle / loop</b></td>
      <td>Even on a circular track, 🐇 Hare closes the gap by 1 step every turn, so they collide within 1 full lap around the <code>N</code> nodes!</td>
      <td><b><code>O(N)</code> Time</b></td>
    </tr>
    <tr>
      <td><b>Extra memory used</b></td>
      <td><b>ZERO breadcrumbs or crates!</b> You only kept track of 2 runners (<code>slow</code> and <code>fast</code>)!</td>
      <td><b><code>O(1)</code> Space</b></td>
    </tr>
  </tbody>
</table>