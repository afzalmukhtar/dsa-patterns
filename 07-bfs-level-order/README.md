# 07. BFS (Breadth-First Search) & Level-Order

> **Think of it like this:** Drop a **pebble into a calm pond** — the ripples spread outward in **perfect rings (Ring 1, then Ring 2, then Ring 3...)**. Because BFS checks EVERY close spot before touching anything farther away, the **very first time** it touches your target, you are **100% GUARANTEED** it's the **SHORTEST path**!

---

## 1. Story 1: Ripples in a Pond (Queue = Fair Waiting Line!)

Imagine you drop a stone at **`Root`** (or a starting tile on a map).
How do you make sure you visit **ALL Ring-1 neighbors** before accidentally wandering deep into Ring-2 or Ring-3?

Use a **Queue (`collections.deque`)** — a **fair bakery line (First-In, First-Out)**!
1. Put the starting spot at the front of the line.
2. **Freeze the current ring size:** `ring_size = len(queue)` *(THIS 1 LINE IS THE MAGIC TRICK!)*
3. Serve ONLY those `ring_size` people (that's the entire current floor/ripple!), and send their children to the **back of the line** for the *next* ripple!

```mermaid
flowchart TD
    L0["🌊 Ripple 0 (Depth 0)<br/><b>[ 3 ]</b>"]
    L0 --> L1A["🌊 Ripple 1 (Depth 1)<br/><b>9</b>"]
    L0 --> L1B["🌊 Ripple 1 (Depth 1)<br/><b>20</b>"]
    L1B --> L2A["🌊 Ripple 2 (Depth 2)<br/><b>15</b>"]
    L1B --> L2B["🌊 Ripple 2 (Depth 2)<br/><b>7</b>"]
```

### Look How One Simple Loop Solves 4 Tree Problems at Once!
* **`102. Level Order`:** Collect every ring into its own list → `[[3], [9, 20], [15, 7]]`!
* **`199. Right Side View`:** Keep ONLY the **last person** in each ring → `[3, 20, 7]`!
* **`637. Average of Levels`:** Take the **average** of each ring → `[3.0, 14.5, 11.0]`!
* **`103. Zigzag Level Order`:** Flip every odd ring backward → `[[3], [20, 9], [15, 7]]`!

---

## 2. Story 2: Multi-Source BFS — "The Spreading Zombie / Rotten Oranges!" (`994`, `542`, `1765`)

**Question (`994. Rotting Oranges`):** You have a crate of fresh oranges (`1`), and **MULTIPLE rotten oranges (`2`)** sit in different corners. Every minute, every rotten orange infects its 4 neighbors (Up, Down, Left, Right). How many minutes until ALL oranges rot?

### The Slow Way
Run BFS separately from every single rotten orange, then compare times. ❌ Way too slow!

### The Genius Multi-Source Trick: Drop ALL Pebbles Into the Pond AT THE EXACT SAME TIME!
Before the `while` loop even begins, toss **EVERY starting rotten orange (`2`)** into the Queue at **Minute 0**!
Now every tick of the `while` loop spreads ALL infection rings simultaneously in lockstep!

```mermaid
flowchart LR
    T0["⏱️ Minute 0 (Queue starts with ALL rotten!)<br/>🍊(0,0) &amp; 🍊(2,2)"] -->|"Ring 1 spreads"| T1["⏱️ Minute 1<br/>Neighbors of BOTH rot at once!"]
    T1 -->|"Ring 2 spreads"| T2["⏱️ Minute 2<br/>Next layer rots!"]
```

**This EXACT same "Drop All Pebbles at Minute 0" trick solves 3 problems in your repo:**
* **`994. Rotting Oranges`:** Start queue with ALL `2`s (rotten oranges)!
* **`542. 01 Matrix`:** Start queue with ALL `0`s (distance 0) and ripple outward to find nearest `0` for every `1`!
* **`1765. Map of Highest Peak`:** Start queue with ALL water cells (`height = 0`) and ripple outward (`+1` height per ring)!

---

## 3. Story 3: Invisible Word-Maze Shortest Path (`127. Word Ladder`, `433. Genetic Mutation`)

What if there's NO tree and NO grid — just words like `"hit"` trying to reach `"cog"` by changing **1 letter at a time**?
Every valid word is just a **stepping stone**, and two words that differ by 1 letter have a **1-step bridge** between them!
Because every step costs **1 move**, BFS ripples out 1 mutation at a time — the **first ripple that lands on `"cog"`** is guaranteed to be the **shortest ladder**!

<details>
  <summary><b>👆 Click here to watch BFS ripple from "hit" to "cog" (Word Ladder 127)</b></summary>
  <br/>
  <table>
    <thead>
      <tr>
        <th>Ripple (Steps)</th>
        <th>Words in This Ring</th>
        <th>Next Unvisited Neighbors Found</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b>Step 1</b></td>
        <td><code>"hit"</code></td>
        <td><code>"hot"</code></td>
      </tr>
      <tr>
        <td><b>Step 2</b></td>
        <td><code>"hot"</code></td>
        <td><code>"dot"</code>, <code>"lot"</code></td>
      </tr>
      <tr>
        <td><b>Step 3</b></td>
        <td><code>"dot"</code>, <code>"lot"</code></td>
        <td><code>"dog"</code>, <code>"log"</code></td>
      </tr>
      <tr>
        <td><b>Step 4</b></td>
        <td><code>"dog"</code>, <code>"log"</code></td>
        <td><b><code>"cog"</code> 🎉 FOUND!</b> (Ladder length = <b>5 words</b>!)</td>
      </tr>
    </tbody>
  </table>
</details>

---

## 4. WAIT! When Does BFS FAIL? (Constraint Lock-In)

1. **Top #1 Beginner Bug (Memory Explosion!):** Always mark a spot as **`visited` THE INSTANT YOU PUSH IT INTO THE QUEUE** — NOT when you pop it! Otherwise 4 neighbors will push the same tile into the queue 4 times!
2. **Weighted Roads (Different Costs!):** BFS assumes every step costs the **EXACT SAME (`1`)**. If Road A costs `$1` and Road B costs `$50`, BFS breaks — use **Dijkstra's Algorithm** (`13-graph-patterns`) instead!

```mermaid
flowchart TD
    Q1{"Do you need SHORTEST PATH (minimum steps/minutes)<br/>or LEVEL-BY-LEVEL tree rings?"}
    Q1 -->|"YES"| Q2{"Do all steps cost the SAME (1 step = 1 move)?"}
    Q2 -->|"YES"| YesBFS["✅ USE BFS (Queue)!<br/>First ripple to touch target WINS!"]
    Q2 -->|"NO (Different weights/tolls)"| NoBFS1["🛑 BFS fails on unequal weights!<br/>Use <b>Dijkstra's Algorithm (Heap)</b>!"]
    Q1 -->|"NO (Need ALL paths, combinations, or deep tree height)"| NoBFS2["🛑 Use <b>DFS / Backtracking</b> instead!"]
```

---

## 5. Simple Python Code (Just Like the Stories)

### Pattern A: Tree Level-Order Rings (`102`)
```python
from collections import deque

def level_order(root) -> list[list[int]]:
    if not root:
        return []

    queue = deque([root])
    rings = []

    while queue:
        ring_size = len(queue)       # Freeze THIS ripple's size!
        current_ring = []

        for _ in range(ring_size):
            node = queue.popleft()   # Serve front of fair line
            current_ring.append(node.val)
            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)

        rings.append(current_ring)

    return rings
```

### Pattern B: Multi-Source Grid Ripple (`994. Rotting Oranges` / `542. 01 Matrix`)
```python
from collections import deque

def multi_source_grid_bfs(grid: list[list[int]]) -> int:
    rows, cols = len(grid), len(grid[0])
    queue = deque()
    fresh = 0

    # Step 1: Drop ALL starting pebbles (2s) into queue at Minute 0!
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == 2:
                queue.append((r, c))
            elif grid[r][c] == 1:
                fresh += 1

    minutes = 0
    directions = [(1, 0), (-1, 0), (0, 1), (0, -1)]

    # Step 2: Spread ripples 1 minute at a time!
    while queue and fresh > 0:
        for _ in range(len(queue)):
            r, c = queue.popleft()
            for dr, dc in directions:
                nr, nc = r + dr, c + dc
                if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == 1:
                    grid[nr][nc] = 2     # Mark visited IMMEDIATELY on push!
                    fresh -= 1
                    queue.append((nr, nc))
        minutes += 1

    return minutes if fresh == 0 else -1
```

---

## 6. Your Practice Ladder (Easy → Hard)

### Stage 1: Tree Ripple Rings (Easy → Medium)
1. [637. Average of Levels in Binary Tree](./problems/637-average-of-levels-in-binary-tree.md) — *Average each ring*
2. [102. Binary Tree Level Order Traversal](./problems/102-binary-tree-level-order-traversal.md) — *Purest BFS blueprint*
3. [199. Binary Tree Right Side View](./problems/199-binary-tree-right-side-view.md) — *Keep only the last item in each ring*
4. [103. Binary Tree Zigzag Level Order Traversal](./problems/103-binary-tree-zigzag-level-order-traversal.md) — *Flip odd rings backward*

### Stage 2: Multi-Source Grid Ripples (Medium)
5. [994. Rotting Oranges](./problems/994-rotting-oranges.md) — *Drop all rotten oranges at Minute 0*
6. [542. 01 Matrix](./problems/542-01-matrix.md) — *Drop all `0`s at Distance 0*
7. [1765. Map of Highest Peak](./problems/1765-map-of-highest-peak.md) — *Exact twin of `542` — drop all water cells at Height 0!*

### Stage 3: Invisible Word-Maze Shortest Path (Medium → Hard)
8. [433. Minimum Genetic Mutation](./problems/433-minimum-genetic-mutation.md) — *Shortest 1-letter DNA bridge*
9. [127. Word Ladder](./problems/127-word-ladder.md) — **Hard Boss** *(Shortest 1-letter word bridge!)*

---

## 7. Time & Space Explained Simply

Let **$V$** be total rooms/nodes/cells, and **$E$** be total hallways/edges connecting them:

<table>
  <thead>
    <tr>
      <th>Concept</th>
      <th>What It Means in Our Pond Story</th>
      <th>Big-O Name</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>Visiting every room &amp; checking neighbors</b></td>
      <td>Every room enters the fair line <b>at most once</b>, and we peek down each connecting hallway once.</td>
      <td><b><code>O(V + E)</code> Time</b> (or <code>O(R * C)</code> for a grid)</td>
    </tr>
    <tr>
      <td><b>Waiting line size (Queue + Visited)</b></td>
      <td>In the widest ripple (like the bottom row of a tree), the line holds up to roughly half the nodes.</td>
      <td><b><code>O(V)</code> Space</b></td>
    </tr>
  </tbody>
</table>