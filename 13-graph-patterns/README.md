# 13. Graph Patterns (Islands, Kahn's, Union-Find, & Dijkstra's)

> **Think of it like this:** A **Graph** is simply **dots (cities/people/classes)** connected by **lines (roads/friendships/rules)**. Once you learn **4 famous named superpowers**, almost every graph problem on earth instantly clicks!

---

## 1. The 10-Second Decision Map (Pick Your Graph Superpower!)

```mermaid
flowchart TD
    G["🗺️ You have a Graph / Grid Problem!"]
    G -->|"Count islands / Paint regions"| A1["🏝️ <b>1. Flood Fill (DFS/BFS)</b>"]
    G -->|"Order tasks with prerequisites /<br/>Detect cycle in directed arrows"| A2["🍳 <b>2. Kahn's Algorithm</b><br/>(Topological Sort)"]
    G -->|"Connect friend groups /<br/>Check if two dots share a group"| A3["🤝 <b>3. Union-Find (DSU)</b><br/>(Boss / Leader Tree)"]
    G -->|"Shortest path with DIFFERENT<br/>road costs / travel times (>= 0)"| A4["🛣️ <b>4. Dijkstra's Algorithm</b><br/>(Min-Heap GPS!)"]
```

---

## 2. Superpower #1: Flood Fill — "Sinking Islands" (`200. Number of Islands`)

Imagine a map of **`1` (Land)** and **`0` (Water)**. How many separate islands exist?
* Walk through every tile on the map.
* The instant you step on **Land (`1`)**, click **`islands += 1`**, and immediately launch a **Flood Fill (DFS/BFS)** that turns that ENTIRE connected island into **Water (`0`)** so you never accidentally count the same island twice!

---

## 3. FAMOUS NAMED ALGORITHM #1: Kahn's Algorithm (`207 / 210. Course Schedule`)

> **Why the name?** Computer scientist **Arthur Kahn** invented this brilliant BFS trick for **Topological Sort** — putting tasks in a valid order when some tasks depend on earlier ones!

### The Analogy: Cooking a Recipe (Zero-Prereq Tasks First!)
Suppose:
* You must **Buy Flour (`0`)** before you can **Mix Dough (`1`)**.
* You must **Mix Dough (`1`)** before you can **Bake Cake (`2`)**.

Give every task a sticky note called **`in_degree`** = **"How many things am I STILL waiting on?"**
1. Toss every task with **`in_degree == 0`** (waiting on NOTHING!) into a **Ready Queue**!
2. Pop a ready task, finish it, and tell every task waiting on it: **"Hey! Subtract 1 from your `in_degree`!"**
3. Whenever a waiting task's `in_degree` drops to **`0`**, toss it into the Ready Queue!
4. **Magic Cycle Detector:** If you finish with **FEWER tasks than total courses**, there MUST be an impossible circular deadlock (`A waits on B` and `B waits on A`)!

```mermaid
flowchart LR
    C0["🛒 0: Buy Flour<br/>in_degree = <b>0</b> (Ready!)"] -->|"Finish 0 →<br/>1's wait drops 1 → 0!"| C1["🥣 1: Mix Dough<br/>in_degree = 1 → <b>0</b>"]
    C1 -->|"Finish 1 →<br/>2's wait drops 1 → 0!"| C2["🎂 2: Bake Cake<br/>in_degree = 1 → <b>0</b>"]
```

---

## 4. FAMOUS NAMED ALGORITHM #2: Union-Find / Disjoint Set Union (DSU)

> **Why the name?** It supports just **TWO lightning-fast operations**:
> 1. **`find(x)`:** *"Who is the ultimate Team Captain of player `x`?"*
> 2. **`union(x, y)`:** *"Merge `x`'s team and `y`'s team into ONE big team!"*

### The Analogy: Schoolyard Team Captains!
At first, every kid is their **own Team Captain** (`parent = [0, 1, 2, 3, 4]`).
* When two kids become friends (`union(0, 1)`), one captain points to the other captain (`0 ← 1`).
* **Super Speed Hack #1 (Path Compression):** Whenever a kid asks *"Who is my ultimate captain?"*, they memorize the top boss directly (`parent[x] = find(parent[x])`) — flattening the chain to **1 hop**!
* **Super Speed Hack #2 (Union by Rank/Size):** Always attach the **smaller team** under the **bigger team's captain** so the tree stays super flat!
* **Instant Cycle Detector (`684. Redundant Connection`):** Before connecting `u` and `v`, ask `find(u) == find(v)`! If they ALREADY share the same captain, adding this wire creates a **CYCLE**!

```mermaid
flowchart LR
    subgraph Before["Before Path Compression"]
        direction TB
        C["Kid 3"] --> B["Kid 2"] --> A["👑 Captain 0"]
    end
    subgraph After["After Path Compression!"]
        direction TB
        C2["Kid 3"] --> A2["👑 Captain 0"]
        B2["Kid 2"] --> A2
    end
    Before -->|"find(3)"| After
```

---

## 5. FAMOUS NAMED ALGORITHM #3: Dijkstra's Algorithm (`743. Network Delay Time`)

> **Why the name?** Dutch legend **Edsger Dijkstra** (yes, the same genius behind Dutch National Flag!) invented the GPS algorithm powering Google Maps!

### The Analogy: Toll Roads & The Cheapest-So-Far Priority Queue!
Regular BFS fails when roads have **different travel times** (e.g., Highway takes **10 mins**, while Shortcut A + Shortcut B takes **2 + 3 = 5 mins**!).
So **swap BFS's plain Queue for a MIN-Heap (`heapq`)** sorted by **`(total_time_so_far, city)`**!

1. Put `(0, start_city)` into the Min-Heap.
2. Always pop the **CLOSEST unvisited city** from the top of the Min-Heap!
   * Because all road times are **positive ($\ge 0$)**, no detour through a farther city could ever beat this time — so the popped city's shortest time is **LOCKED IN FOREVER!**
3. Check its outgoing roads: if `my_time + road_cost < neighbor's best_time`, push `(new_time, neighbor)` into the Min-Heap!

<details>
  <summary><b>👆 Click here to watch Dijkstra beat the direct 10-min highway! (A→B: 2, B→C: 3, A→C: 10)</b></summary>
  <br/>
  <table>
    <thead>
      <tr>
        <th>Step</th>
        <th>Pop Smallest from Min-Heap</th>
        <th>Action &amp; Neighbors Pushed</th>
        <th>Heap After</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b>1</b></td>
        <td><code>(0, A)</code></td>
        <td>Lock <b>A = 0</b>! Push <code>(2, B)</code> and <code>(10, C)</code></td>
        <td><code>[(2, B), (10, C)]</code></td>
      </tr>
      <tr>
        <td><b>2</b></td>
        <td><code>(2, B)</code></td>
        <td>Lock <b>B = 2</b>! From B→C costs <code>2 + 3 = 5</code> → Push <code>(5, C)</code>!</td>
        <td><code>[(5, C), (10, C)]</code></td>
      </tr>
      <tr>
        <td><b>3</b></td>
        <td><code>(5, C)</code></td>
        <td>Lock <b>C = 5 🏆</b>! (Beats direct 10-min road!)</td>
        <td><code>[(10, C)]</code></td>
      </tr>
      <tr>
        <td><b>4</b></td>
        <td><code>(10, C)</code></td>
        <td>C is already locked at <code>5</code> → <b>Skip stale entry!</b></td>
        <td><code>[]</code> (Done!)</td>
      </tr>
    </tbody>
  </table>
</details>

> **BONUS NAMED FAMILY (Quick Glance so You Recognize Them!):**
> * **Negative Road Weights?** Dijkstra breaks! Use **Bellman-Ford Algorithm** (relax all edges $V - 1$ times — e.g., `787. Cheapest Flights Within K Stops`)!
> * **Connect ALL Cities with Cheapest Total Cable (Minimum Spanning Tree)?** Use **Kruskal's Algorithm** (Sort roads cheapest first + Union-Find!) or **Prim's Algorithm** (Min-Heap growing from 1 city — e.g., `1584. Min Cost to Connect All Points`)!

---

## 6. Simple Python Code (Just Like the Stories)

### Pattern A: Kahn's Topological Sort (`207. Course Schedule`)
```python
from collections import deque

def can_finish(num_courses: int, prerequisites: list[list[int]]) -> bool:
    graph = [[] for _ in range(num_courses)]
    in_degree = [0] * num_courses

    for course, prereq in prerequisites:
        graph[prereq].append(course)
        in_degree[course] += 1

    # Start with all tasks waiting on NOTHING (in_degree == 0)
    ready = deque([i for i in range(num_courses) if in_degree[i] == 0])
    finished = 0

    while ready:
        curr = ready.popleft()
        finished += 1
        for nxt in graph[curr]:
            in_degree[nxt] -= 1
            if in_degree[nxt] == 0:
                ready.append(nxt)

    return finished == num_courses  # False if there was a deadlock cycle!
```

### Pattern B: Union-Find / DSU (With Path Compression & Rank)
```python
class UnionFind:
    def __init__(self, n: int):
        self.parent = list(range(n))
        self.rank = [0] * n

    def find(self, x: int) -> int:
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])  # Path compression!
        return self.parent[x]

    def union(self, x: int, y: int) -> bool:
        boss_x, boss_y = self.find(x), self.find(y)
        if boss_x == boss_y:
            return False  # Already same team (adding edge makes a cycle!)
        if self.rank[boss_x] < self.rank[boss_y]:
            boss_x, boss_y = boss_y, boss_x
        self.parent[boss_y] = boss_x
        if self.rank[boss_x] == self.rank[boss_y]:
            self.rank[boss_x] += 1
        return True
```

### Pattern C: Dijkstra's Algorithm (`743. Network Delay Time`)
```python
import heapq

def dijkstra(n: int, adj: dict[int, list[tuple[int, int]]], start: int) -> dict[int, int]:
    heap = [(0, start)]  # (total_time, node)
    best_time = {}

    while heap:
        time, node = heapq.heappop(heap)
        if node in best_time:
            continue     # Already locked in a faster route!
        best_time[node] = time

        for neighbor, weight in adj[node]:
            if neighbor not in best_time:
                heapq.heappush(heap, (time + weight, neighbor))

    return best_time
```

---

## 7. Your Practice Ladder (Easy → Hard)

1. **200. Number of Islands** (Medium) — *Flood Fill: sink every island you touch*
2. **133. Clone Graph** (Medium) — *DFS/BFS + HashMap `{old_node: copy_node}`*
3. **207. Course Schedule** (Medium) — **Kahn's Algorithm** *(Detect deadlock cycle)*
4. **210. Course Schedule II** (Medium) — **Kahn's Algorithm** *(Return the actual recipe order)*
5. **684. Redundant Connection** (Medium) — **Union-Find** *(First edge whose endpoints share a captain!)*
6. **743. Network Delay Time** (Medium) — **Dijkstra's Algorithm** *(Purest weighted shortest path)*
7. **1584. Min Cost to Connect All Points** (Medium) — **Kruskal's / Prim's MST**
8. **787. Cheapest Flights Within K Stops** (Medium) — **Bellman-Ford** *(At most `K + 1` rounds)*

---

## 8. Time & Space Explained Simply

Let **$V$** = number of nodes (cities), **$E$** = number of edges (roads):

<table>
  <thead>
    <tr>
      <th>Algorithm</th>
      <th>What It Means in Our Stories</th>
      <th>Big-O Time</th>
      <th>Big-O Space</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>Flood Fill &amp; Kahn's Algorithm</b></td>
      <td>Visits every node and walks every arrow once.</td>
      <td><code>O(V + E)</code></td>
      <td><code>O(V + E)</code></td>
    </tr>
    <tr>
      <td><b>Union-Find (with Path Compression + Rank)</b></td>
      <td>Flattened captain tree is practically <b>1 instant hop</b>! (Inverse Ackermann $\alpha(N) \le 4$!)</td>
      <td><code>O(E * α(V)) ≈ O(E)</code></td>
      <td><code>O(V)</code></td>
    </tr>
    <tr>
      <td><b>Dijkstra's Algorithm (Min-Heap)</b></td>
      <td>Each road push/pop bubbles through the Min-Heap in <code>log V</code> time.</td>
      <td><code>O((V + E) log V)</code></td>
      <td><code>O(V + E)</code></td>
    </tr>
  </tbody>
</table>