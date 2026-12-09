# 🧠 DSA Patterns — A Structured Learning Guide

> A structured, pattern-first approach to mastering Data Structures & Algorithms.
> This repository is designed to help you build intuition and solve problems systematically, one pattern at a time.

---

## 📖 What Is This?

This repository is a comprehensive guide to learning Data Structures and Algorithms. Instead of grinding random LeetCode problems, this guide focuses on teaching you **how to think** by studying **recurring patterns** that show up across hundreds of problems.

Each folder contains:
- **A deep-dive README** — the intuition, everyday analogy, visual mental model, constraint lock-in, Python templates, and practice ladder for that pattern.
- **Problem files** — curated problem statements and clear, well-commented solutions demonstrating the pattern in action.

The goal isn't to memorize solutions. It's to **recognize patterns from first principles** and build solutions systematically.

### 🌟 Bonus: Practice Lists & Master Recap
We have mapped the famous **Blind 75** and **NeetCode 150** problem lists into these **16 patterns**, complete with frequent company tags (Meta, Amazon, Google, etc.), plus a single-source-of-truth revision guide:
- [📑 Master DSA Recap & Code Index](./RECAP.md)
- [🎯 NeetCode 150 Pattern Mapping](./practice/neetcode150.md)
- [🎯 Blind 75 Pattern Mapping](./practice/blind75.md)

---

## 🗂️ Pattern Index (01 → 16 Prerequisite Order)

| # | Pattern | Core Idea | Typical Complexity |
| :-: | :--- | :--- | :--- |
| 01 | [HashMap / Frequency Map](./01-hashmap-frequency-map/README.md) | Trade space for $O(1)$ lookups & frequency counting | $O(n)$ time, $O(n)$ space |
| 02 | [Two Pointers](./02-two-pointers/README.md) | Two indices moving toward/away from each other | $O(n)$ time, $O(1)$ space |
| 03 | [Sliding Window](./03-sliding-window/README.md) | A moving subarray/substring of variable or fixed size | $O(n)$ time, $O(k)$ space |
| 04 | [Fast & Slow Pointers](./04-fast-slow-pointers/README.md) | Two pointers moving at 1x and 2x speeds | $O(n)$ time, $O(1)$ space |
| 05 | [Prefix Sum](./05-prefix-sum/README.md) | Precompute cumulative totals for $O(1)$ range queries | $O(1)$ query, $O(n)$ build |
| 06 | [Binary Search](./06-binary-search/README.md) | Eliminate half the sorted/monotonic search space each step | $O(\log n)$ time |
| 07 | [Intervals](./07-intervals/README.md) | Sort + sweep for overlapping ranges & Activity Selection | $O(n \log n)$ time |
| 08 | [Greedy](./08-greedy/README.md) | Always pick the locally optimal choice (when safe) | $O(n)$ or $O(n \log n)$ |
| 09 | [Monotonic Stack & Deque](./09-monotonic-stack/README.md) | Maintain a waiting bench in sorted order | $O(n)$ time, $O(n)$ space |
| 10 | [Heap / Priority Queue](./10-heap-priority-queue/README.md) | Instant access to min/max priority item | $O(n \log k)$ / $O(\log n)$ per op |
| 11 | [Bit Manipulation](./11-bit-manipulation/README.md) | Use binary switches & XOR for $O(1)$ space tricks | $O(1)$ or $O(n)$ |
| 12 | [BFS / Level Order](./12-bfs-level-order/README.md) | Explore trees & grids ring by ring using a queue | $O(V + E)$ time |
| 13 | [DFS & Backtracking](./13-dfs-backtracking/README.md) | Explore paths deeply; Choose → Explore → Undo | $O(n)$ tree / $O(2^n)$ backtrack |
| 14 | [Trie (Prefix Tree)](./14-trie/README.md) | Shared character hallways for prefix & wildcard search | $O(L)$ per word |
| 15 | [Graph Patterns](./15-graph-patterns/README.md) | Flood Fill, Kahn's Topo Sort, Union-Find, Dijkstra's | $O(V + E)$ to $O(E \log V)$ |
| 16 | [Dynamic Programming](./16-dynamic-programming/README.md) | Cache overlapping subproblems instead of recomputing | Varies ($O(n)$ to $O(mn)$) |

---

## 🧭 Prep Order & Prerequisite Map (Why 01 → 16?)

This repository is ordered so **every previous pattern directly unlocks the next one with zero gaps**:

1. **HashMap comes first (`01`):** Half of Sliding Window (`3`, `76`, `438`, `567`, `904`, `2461`) and Prefix Sum (`560`) use a HashMap inside them — learning it at `#01` removes friction everywhere else.
2. **Intervals → Greedy come before DP (`07` → `08` → `16`):** Intervals introduces *Activity Selection* (your first Greedy insight), Greedy introduces *Kadane's* and shows where local choices break (*Alien Coins*), and **Dynamic Programming (`16`)** lands at the end as the Final Boss that fixes it.
3. **Trie follows DFS before Graphs (`13` → `14` → `15`):** Trie only needs `Tree + HashMap + DFS`, whereas Graph Patterns combines `BFS + DFS + Heap (Dijkstra's)`.
4. **Every pattern has a unique `01`–`16` slot** so the study path matches the folder layout 1-to-1.

### 🔗 Visual Prerequisite Map

```mermaid
flowchart TD
    P1["<b>01. HashMap</b><br/>(Universal building block)"]
    P2["<b>02. Two Pointers</b><br/>(Beat HashMap space when sorted!)"]
    P3["<b>03. Sliding Window</b><br/>(Two Pointers + HashMap!)"]
    P4["<b>04. Fast & Slow Pointers</b><br/>(Two Pointers on Linked Lists)"]
    P5["<b>05. Prefix Sum</b><br/>(Fixes Sliding Window negatives via HashMap!)"]
    P6["<b>06. Binary Search</b><br/>(Sorted insight -> cut in half!)"]
    P7["<b>07. Intervals</b><br/>(Sorting + scanning + Activity Selection)"]
    P8["<b>08. Greedy</b><br/>(Intervals intuition + Kadane's + Alien Coins trap)"]
    P9["<b>09. Monotonic Stack & Deque</b><br/>(Sliding Window Max + Waiting Bench)"]
    P10["<b>10. Heap / Priority Queue</b><br/>(Top-K + upgrades Greedy/Intervals)"]
    P11["<b>11. Bit Manipulation</b><br/>(O(1) breather; upgrades HashMap #136)"]
    P12["<b>12. BFS / Level-Order</b><br/>(Queues on Trees & Grids)"]
    P13["<b>13. DFS & Backtracking</b><br/>(Recursion + Choose/Explore/Undo)"]
    P14["<b>14. Trie</b><br/>(Tree + HashMap doors + DFS wildcards)"]
    P15["<b>15. Graph Patterns</b><br/>(BFS + DFS + Kahn's + Union-Find + Dijkstra's Heap!)"]
    P16["<b>16. Dynamic Programming</b><br/>(DFS Recursion + HashMap Memo + Greedy's Alien Coins!)"]

    P1 --> P2 --> P3 --> P4
    P1 --> P3
    P3 --> P5
    P1 --> P5
    P2 --> P6
    P2 --> P7 --> P8
    P3 --> P9
    P8 --> P10
    P1 --> P11
    P9 --> P12 --> P13 --> P14
    P12 --> P15
    P13 --> P15
    P10 --> P15
    P13 --> P16
    P8 --> P16
    P1 --> P16
```

### 📋 How Each Topic Unlocks the Next

| # | Pattern | Why It Sits Right Here (What Previous Topic Unlocks It!) |
| :-: | :--- | :--- |
| **01** | [HashMap / Frequency Map](./01-hashmap-frequency-map/README.md) | Zero prerequisites; unlocks Sliding Window, Prefix Sum, Trie, Graphs, & DP Memo. |
| **02** | [Two Pointers](./02-two-pointers/README.md) | Directly contrasts with HashMap (*"Sorted? Drop the HashMap and save $O(N)$ space!"*). |
| **03** | [Sliding Window](./03-sliding-window/README.md) | Literally combines **02 (Two Pointers)** + **01 (HashMap)**! |
| **04** | [Fast & Slow Pointers](./04-fast-slow-pointers/README.md) | Evolves **02 (Two Pointers)** onto Linked Lists & cycles. |
| **05** | [Prefix Sum](./05-prefix-sum/README.md) | Immediately answers *"What breaks **03 (Sliding Window)**?"* → Negative numbers! Fixed via **01 (HashMap)**! |
| **06** | [Binary Search](./06-binary-search/README.md) | Takes sorted-array thinking from **02** from $O(N)$ down to $O(\log N)$. |
| **07** | [Intervals](./07-intervals/README.md) | Uses sorting + single-pass scanning, and introduces **Activity Selection** (your first Greedy!). |
| **08** | [Greedy](./08-greedy/README.md) | Expands **07 (Intervals)** into general Greedy + **Kadane's**, and plants the **Alien Coins** seed for DP! |
| **09** | [Monotonic Stack & Deque](./09-monotonic-stack/README.md) | Introduces Stack/Deque mechanics and ties back to **03 (Sliding Window Max `239`)**. |
| **10** | [Heap / Priority Queue](./10-heap-priority-queue/README.md) | Upgrades Top-K (**01**) and Greedy (**08**), and pre-loads the **Min-Heap** needed for Dijkstra's! |
| **11** | [Bit Manipulation](./11-bit-manipulation/README.md) | Quick, fun $O(1)$ breather before Trees/Graphs/DP; upgrades `136. Single Number` from **01**. |
| **12** | [BFS / Level-Order](./12-bfs-level-order/README.md) | Uses the `deque` from **09** to introduce Tree & Grid traversal gently (no recursion needed yet!). |
| **13** | [DFS & Backtracking](./13-dfs-backtracking/README.md) | Introduces recursion on the exact same Trees from **12**, then adds Backtracking (`Choose → Explore → Undo`). |
| **14** | [Trie (Prefix Tree)](./14-trie/README.md) | Literally just a **12/13 Tree** + **01 HashMap** doors + **13 DFS** for wildcards & Boggle! |
| **15** | [Graph Patterns](./15-graph-patterns/README.md) | Grand Avengers team-up: **12 (BFS)** + **13 (DFS)** + **10 (Heap for Dijkstra's)**! |
| **16** | [Dynamic Programming](./16-dynamic-programming/README.md) | Final Boss: **13 (DFS Recursion)** + **01 (HashMap Memo)** + **08 (Kadane's & fixing Alien Coins)**! |

---

## 🔁 Recommended Learning Workflow

```
1. Follow the 01 → 16 Prep Order (Read the README in each folder)
       ↓
2. Learn to recognize the signals & constraints in a problem statement
       ↓
3. Think through the progression: brute force → optimal
       ↓
4. Attempt to code the solution yourself
       ↓
5. Compare with the provided solutions & review RECAP.md
```

---

## 📁 Folder Structure

```
dsa-patterns/
├── README.md                          ← You are here
├── RECAP.md                           ← 16-pattern master revision & code index
├── SYSTEM.md                          ← AI DSA teacher system prompt
├── practice/
│   ├── blind75.md                     ← Blind 75 mapped to all 16 patterns
│   └── neetcode150.md                 ← NeetCode 150 mapped to all 16 patterns
├── 01-hashmap-frequency-map/
│   ├── README.md                      ← Full pattern notes
│   └── problems/
│       ├── 1-two-sum.md               ← Problem statement
│       └── 1-two-sum.py               ← Example solution
├── 02-two-pointers/
│   ├── README.md
│   └── problems/
│       ├── 167-two-sum-ii-input-array-is-sorted.md
│       └── 167-two-sum-ii-input-array-is-sorted.py
└── ... (same structure for all 16 patterns)
```

---

## 🤖 AI Learning Assistant

If you are using an AI coding agent or an LLM to help you learn and practice, provide it with the system instructions found in [`SYSTEM.md`](./SYSTEM.md). This prompt will instruct the AI to act as your personal DSA teacher, guiding you through the patterns systematically with visual explanations and preventing it from simply giving you the answers right away.

---

## 🧭 How to Use This Repo

- **Learning a new pattern?** → Follow `01` → `16` and open each folder's `README.md`.
- **Looking at a specific problem?** → Go to `problems/` inside the relevant pattern folder (or jump from [`RECAP.md`](./RECAP.md)).
- **Each `.md` problem file** contains: the problem statement, constraints, examples, and the thought process.
- **Each `.py` file** contains: a solution with comments explaining the application of the pattern.

---

## 🛠️ Setup

```bash
git clone https://github.com/afzalmukhtar/dsa-patterns.git
cd dsa-patterns
```

No external dependencies. Just pure problem-solving. 🧠

---

## 📈 Progress Tracker

| # | Pattern | Status | Problems Available |
| :-: |---------|--------|--------------------|
| 01 | [HashMap / Frequency Map](./01-hashmap-frequency-map/README.md) | 🔄 In Progress | 8 |
| 02 | [Two Pointers](./02-two-pointers/README.md) | 🔄 In Progress | 16 |
| 03 | [Sliding Window](./03-sliding-window/README.md) | 🔄 In Progress | 15 |
| 04 | [Fast & Slow Pointers](./04-fast-slow-pointers/README.md) | 🔄 In Progress | 4 |
| 05 | [Prefix Sum](./05-prefix-sum/README.md) | 🔄 In Progress | 1 |
| 06 | [Binary Search](./06-binary-search/README.md) | 🔄 In Progress | 5 |
| 07 | [Intervals](./07-intervals/README.md) | ⏳ Not Started | 0 |
| 08 | [Greedy](./08-greedy/README.md) | ⏳ Not Started | 0 |
| 09 | [Monotonic Stack & Deque](./09-monotonic-stack/README.md) | 🔄 In Progress | 6 |
| 10 | [Heap / Priority Queue](./10-heap-priority-queue/README.md) | ⏳ Not Started | 0 |
| 11 | [Bit Manipulation](./11-bit-manipulation/README.md) | ⏳ Not Started | 0 |
| 12 | [BFS / Level Order](./12-bfs-level-order/README.md) | 🔄 In Progress | 9 |
| 13 | [DFS & Backtracking](./13-dfs-backtracking/README.md) | 🔄 In Progress | 4 |
| 14 | [Trie (Prefix Tree)](./14-trie/README.md) | ⏳ Not Started | 0 |
| 15 | [Graph Patterns](./15-graph-patterns/README.md) | 🔄 In Progress | 0 |
| 16 | [Dynamic Programming](./16-dynamic-programming/README.md) | 🔄 In Progress | 1 |

---

*Built with curiosity, designed for mastery. 🚀*
