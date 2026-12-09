# 🧠 DSA Master Recap: Pattern Recognition, Named Algorithms, Pseudocode & Code Index

> **Your single-source-of-truth revision guide.** Designed for fast, thorough revision *after* learning all **16 patterns**. Use this to train your **question-reading instincts** (how to dissect constraints and choose the right pattern), revise **every famous named algorithm**, review **clean pseudocode & Python algorithms** for every sub-pattern, and jump straight to all **69 implemented solutions** in your repository.

---

## 📊 1. All-16 Mastery Dashboard (Easy → Hard)

| Block | # | Pattern | 1-Line Analogy Anchor | Named Algorithms & Iconic Families | Repo Files | Folder Guide |
| :---: | :-: | :--- | :--- | :--- | :-: | :-: |
| **1. Core** | **01** | [**HashMap / Frequency Map**](#01-hashmap--frequency-map) | Labeled fruit crates & weighing scales | **Boyer-Moore Voting**, `1. Two Sum` | **8** | [📂 Guide](./05-hashmap-frequency-map/README.md) |
| **1. Core** | **02** | [**Prefix Sum**](#02-prefix-sum) | Piggy bank notebook & two flashlights | Prefix + HashMap (`560`), Two Flashlights (`238`) | **1** | [📂 Guide](./04-prefix-sum/README.md) |
| **1. Core** | **03** | [**Two Pointers**](#03-two-pointers) | Two hands on a sorted toy shelf | **Dutch National Flag**, `2Sum→3Sum→4Sum`, Water Twins | **16** | [📂 Guide](./01-two-pointers/README.md) |
| **1. Core** | **04** | [**Sliding Window**](#04-sliding-window) | Cardboard candy frame & hungry caterpillar | **Stock I** (`121`), Fixed & Variable Windows | **15** | [📂 Guide](./02-sliding-window/README.md) |
| **2. Smart** | **05** | [**Fast & Slow Pointers**](#05-fast--slow-pointers) | Tortoise (1x) & Hare (2x) race track | **Floyd's Cycle-Finding Algorithm** | **4** | [📂 Guide](./03-fast-slow-pointers/README.md) |
| **2. Smart** | **06** | [**Binary Search**](#06-binary-search) | Rip dictionary in half / Lightbulb switch | Exact, Left/Right Boundary, Answer Space | **5** | [📂 Guide](./03-binary-search/README.md) |
| **2. Smart** | **07** | [**Intervals**](#07-intervals) | Sticky notes on a timeline & door clicker | **Activity Selection**, **Sweep Line** | *Core* | [📂 Guide](./11-intervals/README.md) |
| **2. Smart** | **08** | [**Greedy**](#08-greedy) | Cashier coins, kangaroo, & Alien Coins trap | **Kadane's Algorithm**, **Stock II** (`122`) | *Core* | [📂 Guide](./10-greedy/README.md) |
| **3. Structs** | **09** | [**Monotonic Stack & Deque**](#09-monotonic-stack--deque) | Waiting bench & VIP clubhouse two doors | **Monotonic Deque** (`239`), Histogram (`84`) | **6** | [📂 Guide](./06-monotonic-stack/README.md) |
| **3. Structs** | **10** | [**Heap / Priority Queue**](#10-heap--priority-queue) | ER triage board, VIP table, & seesaw | **Floyd's `heapify`**, Two-Heaps Median, K-Way Merge | *Core* | [📂 Guide](./12-heap-priority-queue/README.md) |
| **3. Structs** | **11** | [**Trie (Prefix Tree)**](#11-trie-prefix-tree) | Shared letter hallways + ⭐ Gold Star | Wildcard DFS (`211`), Boggle Pruning (`212`) | *Core* | [📂 Guide](./14-trie/README.md) |
| **3. Structs** | **12** | [**Bit Manipulation**](#12-bit-manipulation) | ON/OFF light switches & XOR twin eraser | **Brian Kernighan's** `n & (n - 1)`, XOR Twins | *Core* | [📂 Guide](./15-bit-manipulation/README.md) |
| **4. Bosses** | **13** | [**BFS / Level-Order**](#13-bfs--level-order) | Pond ripples (Drop all pebbles at $t=0$!) | **Multi-Source BFS**, Word Ladder (`127`) | **9** | [📂 Guide](./07-bfs-level-order/README.md) |
| **4. Bosses** | **14** | [**DFS & Backtracking**](#14-dfs--backtracking) | Lazy manager & dressing-room undo button | Top-Down/Bottom-Up Tree, Choose–Explore–Undo | **4** | [📂 Guide](./08-dfs-backtracking/README.md) |
| **4. Bosses** | **15** | [**Graph Patterns**](#15-graph-patterns) | Sinking islands, recipes, captains, & GPS | **Kahn's**, **Union-Find (DSU)**, **Dijkstra's**, Bellman-Ford, MST | *Core* | [📂 Guide](./13-graph-patterns/README.md) |
| **4. Bosses** | **16** | [**Dynamic Programming**](#16-dynamic-programming) | Lazy genius's sticky-note wall | **Kadane's**, 0/1 & Unbounded Knapsack, 2D Grids, LCS | **1** | [📂 Guide](./09-dynamic-programming/README.md) |

**Total Implemented Solutions Indexed:** **69 Problems** (Markdown + Python) | **Practice Checklists:** [🎯 Blind 75](./practice/blind75.md) | [🎯 NeetCode 150](./practice/neetcode150.md)

---

## 🧭 2. How to Understand ANY Question & Choose the Right Pattern

Never jump straight into coding! Before writing a single line, **dissect the question in 4 quick checks**:

### Step A: Read the Input Shape & Goal (3-Second Flowchart)

```mermaid
flowchart TD
    Start["🧐 Read the Problem Statement"]

    Start -->|"Contiguous subarray or substring?"| Q_Sub{"Can numbers be NEGATIVE?"}
    Q_Sub -->|"NO (All positive / char counts / fixed size k)"| SW["🪟 Sliding Window"]
    Q_Sub -->|"YES (Negatives break shrinking!)"| PS["📒 Prefix Sum + HashMap<br/>(or Kadane's for Max Sum)"]

    Start -->|"Pairs / Triplets / Palindrome / In-place cleanup?"| Q_Sort{"Sorted OR allowed to sort?"}
    Q_Sort -->|"YES"| TP["🙌 Two Pointers<br/>(Sort + Pin for 3Sum / 4Sum)"]
    Q_Sort -->|"NO (Unsorted + need original indices)"| HM["📦 HashMap (Missing Piece!)"]

    Start -->|"Sorted / Rotated / Min-Max feasible speed or capacity?"| BS["📖 Binary Search"]
    Start -->|"Linked list cycle / middle / O(1) array duplicate?"| FS["🐢🐇 Fast & Slow (Floyd's)"]
    Start -->|"Meetings / overlaps / timeline intervals?"| INT["📅 Intervals<br/>(Start-sort / End-sort / Sweep Line)"]
    Start -->|"Next greater or smaller / span / histogram / window max?"| MS["🪑 Monotonic Stack / Deque"]
    Start -->|"Top-K / K-th item / Streaming Median / Merge K?"| HP["🏥 Heap / Priority Queue"]
    Start -->|"Word prefixes / Autocomplete / Wildcards / Word Grid?"| TR["🚪 Trie (Prefix Tree)"]
    Start -->|"Lonely element / Power of 2 / O(1) bit ops?"| BIT["💡 Bit Manipulation"]

    Start -->|"Tree, Grid, or Graph?"| Q_G{"What is it asking for?"}
    Q_G -->|"Shortest UNWEIGHTED steps / Level rings / Multi-fire"| BFS["🌊 BFS (Queue)"]
    Q_G -->|"Shortest WEIGHTED path (weights >= 0)"| DIJ["🛣️ Dijkstra's (Min-Heap)"]
    Q_G -->|"Prerequisites / Dependency order / Directed cycle"| KAHN["🍳 Kahn's Topological Sort"]
    Q_G -->|"Dynamic groups / Undirected cycle / Connections"| UF["🤝 Union-Find (DSU)"]
    Q_G -->|"List ALL combos / Tree height, diameter, paths"| DFS["🕵️ DFS & Backtracking"]

    Start -->|"Min/Max cost or COUNT total ways?"| Q_DP{"Does local best ALWAYS work?"}
    Q_DP -->|"YES (No Alien Coins trap!)"| GR["🪙 Greedy"]
    Q_DP -->|"NO (Local choice traps future!)"| DP["🗒️ Dynamic Programming"]
```

### Step B: Translate Prompt Words into Pattern Clues

| Exact Words / Clues in the Question | What Your Brain Should Immediately Think |
| :--- | :--- |
| *"Sorted array"* + *"find pair / target"* | **Two Pointers** ($O(n)$) or **Binary Search** ($O(\log n)$) — *don't waste space on a HashMap!* |
| *"Unsorted array"* + *"return **indices**"* | **HashMap** (sorting destroys original indices!) |
| *"Longest / shortest **contiguous** subarray or substring"* | **Sliding Window** — *immediately check: can numbers be negative?* |
| *"Subarray sum equals $k$"* + **negative numbers allowed** | **Prefix Sum + HashMap** (seed `{0: 1}`) |
| *"Minimum speed / capacity / days so that it is **possible**..."* | **Binary Search on Answer Space** (`[False, False, True, True]`) |
| *"In-place"* / *"$O(1)$ extra space"* on array or linked list | **Two Pointers**, **Dutch Flag**, **Floyd's Fast/Slow**, **Boyer-Moore**, or **XOR** |
| *"Next warmer / taller / greater / smaller"* or *"largest rectangle"* | **Monotonic Stack** (store **indices**, answer happens at **pop time**) |
| *"Top $K$"*, *"$K$-th largest/smallest"*, *"running median"*, *"merge $K$"* | **Heap / Priority Queue** (Remember: $K$ Largest $\implies$ **Min-Heap** of size $K$!) |
| *"Minimum steps / minutes / mutations"* (all moves cost 1) | **BFS** (if multiple start points at $t=0 \implies$ **Multi-Source BFS**) |
| *"Minimum time / cost / delay"* (roads have different weights $\ge 0$) | **Dijkstra's Algorithm** (if negative weights or "at most $K$ stops" $\implies$ **Bellman-Ford**) |
| *"Prerequisites"*, *"course order"*, *"build dependencies"* | **Topological Sort (Kahn's Algorithm)** |
| *"Find ALL subsets / permutations / combinations / paths"* | **Backtracking** (`Choose → Explore → Undo`) |
| *"COUNT total ways"* or *"MIN/MAX cost"* (and Greedy fails) | **Dynamic Programming** (write the 4-Step Recipe before coding!) |

### Step C: Decode the Constraints ($N$) Before Choosing an Algorithm

| Constraint Given in Prompt | Max Safe Time Complexity | Patterns That Match This Constraint |
| :--- | :--- | :--- |
| $N \le 20$ | $O(2^N)$ or $O(N!)$ | **Backtracking** (Subsets, Permutations, N-Queens), Bitmask DP |
| $N \le 500$ | $O(N^3)$ | **4Sum**, Floyd-Warshall, Interval DP |
| $N \le 2{,}000$ | $O(N^2)$ | **3Sum**, **2D DP** (LCS, Edit Distance, Knapsack) |
| $N \le 10^5$ | $O(N \log N)$ or $O(N)$ | **Sorting + 2P**, **Intervals**, **Heaps**, **Sliding Window**, **HashMap**, **Stack**, **1D DP**, **BFS/DFS** |
| $N \ge 10^7$ | $O(\log N)$ or $O(1)$ | **Binary Search** (Answer Space!), **Math**, **Bit Manipulation** |

### Step D: The "Trap-Buster" Matrix (When NOT to Use a Pattern!)

| Tempting Trap | Why It Silently Breaks | Switch Immediately To... |
| :--- | :--- | :--- |
| **Sliding Window** with **negative numbers** | Shrinking the left drops a negative number, making the sum go *UP*! | **Prefix Sum + HashMap** (`560`) or **Kadane's** (`53`) |
| **HashMap** on an **already sorted** array | Wastes $O(N)$ memory when order already groups or directs you | **Two Pointers** (`167`, `26`) or **Binary Search** (`704`) |
| **Two Pointers** on unsorted **`1. Two Sum`** | Sorting scrambles the original indices the prompt asks for! | **HashMap** (`val -> index`) |
| **Greedy** on **Alien Coins `[1, 3, 4]`** for `6` | Grabbing `4` first forces `4+1+1` (3 coins) instead of `3+3` (2 coins) | **Dynamic Programming** (`322. Coin Change`) |
| **BFS** on a graph with **unequal weights** | Fewer hops might cost way more total toll than a 2-hop shortcut! | **Dijkstra's Algorithm** (`743`) |
| **Dijkstra's** on **negative edge weights** | A locked-in node could later become cheaper via a negative edge | **Bellman-Ford** (`787`) |
| **Backtracking** to **COUNT** ways when $N \ge 30$ | Exploring $2^N$ branches explodes into Time Limit Exceeded (TLE)! | **Dynamic Programming** |

### Step E: The 5-Step Out-Loud Interview Protocol
1. **Clarify Constraints (1–2 min):** Ask about empty inputs, duplicates, negative numbers, sorted vs. unsorted, and $O(1)$ space limits.
2. **State Brute Force & Bottleneck (1 min):** *"Checking every pair takes $O(N^2)$ because we re-scan elements we already passed."*
3. **Name the Pattern & Core Invariant (1–2 min):** State *why* your pattern eliminates the wasted work.
4. **Write Clean Code from Template (10–15 min):** Guard clauses first, clear variable names, standard loop boundaries.
5. **Dry-Run & Verify Big-O (2–3 min):** Trace 1 normal input + 1 edge case (`[]`, `[1]`, all duplicates) line by line.

---

# 📚 3. All 16 Pattern Recaps, Named Algorithms, Pseudocode & Code Index

---

## Block 1: Core Foundations

---

### 01. HashMap / Frequency Map

> **Folder:** [📂 `05-hashmap-frequency-map`](./05-hashmap-frequency-map/README.md) | **Implemented:** 8 Problems
> **Analogy Anchor:** Labeled fruit crates & weighing scales — empty the crate **once** ($O(N)$), grab any label **instantly** ($O(1)$).
> **When NOT to Use:** If the input is **already sorted** (conveyor belt!), you can usually solve it in $O(1)$ space with **Two Pointers** or a single running counter.

#### 🏆 Named Algorithms & Families in This Section
* **`2Sum → 3Sum → 4Sum` Split:** Unsorted + original indices (`1. Two Sum`) $\implies$ **HashMap**. Sorted (`167`) or returning values (`15`, `18`) $\implies$ **Sort + Two Pointers**.
* **Boyer-Moore Voting Algorithm (`169. Majority Element`):** Find the element appearing $> 50\%$ of the time in **$O(1)$ space**! Analogy: *Arena Battle* — whenever two fighters from different teams meet, they cancel 1-for-1; a true $> 50\%$ majority is **guaranteed** to survive!

#### 📝 Pseudocode & Clean Algorithms to Revise

**Sample 1: Missing Puzzle Piece (`1. Two Sum`)**
```text
PSEUDOCODE:
1. Create empty map: seen[value] = index
2. For each (i, x) in nums:
       missing = target - x
       if missing is already in seen:
           return [seen[missing], i]
       seen[x] = i
```
```python
def two_sum(nums: list[int], target: int) -> list[int]:
    seen = {}
    for i, x in enumerate(nums):
        missing = target - x
        if missing in seen:
            return [seen[missing], i]
        seen[x] = i
    return []
```

**Sample 2: Frequency Scales + Bucket Sort Top-K (`347. Top K Frequent Elements` — $O(N)$ without Heap!)**
```text
PSEUDOCODE:
1. Count frequency of every value into a HashMap.
2. Create buckets array of size (N + 1), where buckets[freq] holds all numbers with that count.
3. Walk buckets backward from N down to 1, collecting numbers until you have K items.
```
```python
from collections import Counter

def top_k_frequent(nums: list[int], k: int) -> list[int]:
    counts = Counter(nums)
    buckets = [[] for _ in range(len(nums) + 1)]

    for val, freq in counts.items():
        buckets[freq].append(val)

    result = []
    for freq in range(len(buckets) - 1, 0, -1):
        for val in buckets[freq]:
            result.append(val)
            if len(result) == k:
                return result
    return result
```

**Sample 3: HashSet Streak-Start Only (`128. Longest Consecutive Sequence`)**
```python
def longest_consecutive(nums: list[int]) -> int:
    num_set = set(nums)
    best = 0

    for x in num_set:
        if x - 1 not in num_set:      # ONLY start counting from the beginning of a streak!
            curr = x
            streak = 1
            while curr + 1 in num_set:
                curr += 1
                streak += 1
            best = max(best, streak)

    return best
```

**Sample 4: Named Algorithm — Boyer-Moore Voting (`169. Majority Element`, $O(1)$ Space)**
```python
def majority_element(nums: list[int]) -> int:
    champion = None
    votes = 0

    for x in nums:
        if votes == 0:
            champion = x              # Empty throne -> new champion!
        votes += 1 if x == champion else -1

    return champion
```

#### 📂 Repo Problem Index (8 Problems)

| # | Problem (.md) | Solution (.py) | Sub-Pattern | Key Invariant | Time / Space |
| :-: | :--- | :--- | :--- | :--- | :-: |
| 1 | [`📄 LC 1: Two Sum`](./05-hashmap-frequency-map/problems/1-two-sum.md) | [`💻 1-two-sum.py`](./05-hashmap-frequency-map/problems/1-two-sum.py) | Missing Piece | Check `target - x in seen` before inserting `x` | $O(n)$ / $O(n)$ |
| 49 | [`📄 LC 49: Group Anagrams`](./05-hashmap-frequency-map/problems/49-group-anagrams.md) | [`💻 49-group-anagrams.py`](./05-hashmap-frequency-map/problems/49-group-anagrams.py) | Canonical Key | Key = `tuple(sorted(word))` or 26-letter count tuple | $O(nk \log k)$ / $O(nk)$ |
| 128 | [`📄 LC 128: Longest Consecutive Sequence`](./05-hashmap-frequency-map/problems/128-longest-consecutive-sequence.md) | [`💻 128-longest-consecutive-sequence.py`](./05-hashmap-frequency-map/problems/128-longest-consecutive-sequence.py) | Streak Start | Only grow upward if `x - 1 not in num_set` | $O(n)$ / $O(n)$ |
| 136 | [`📄 LC 136: Single Number`](./05-hashmap-frequency-map/problems/136-single-number.md) | [`💻 136-single-number.py`](./05-hashmap-frequency-map/problems/136-single-number.py) | XOR / Map | $x \oplus x = 0 \implies$ XOR all for $O(1)$ space | $O(n)$ / $O(1)$ |
| 217 | [`📄 LC 217: Contains Duplicate`](./05-hashmap-frequency-map/problems/217-contains-duplicate.md) | [`💻 217-contains-duplicate.py`](./05-hashmap-frequency-map/problems/217-contains-duplicate.py) | HashSet | Return `True` on first duplicate hit | $O(n)$ / $O(n)$ |
| 242 | [`📄 LC 242: Valid Anagram`](./05-hashmap-frequency-map/problems/242-valid-anagram.md) | [`💻 242-valid-anagram.py`](./05-hashmap-frequency-map/problems/242-valid-anagram.py) | Freq Scales | `Counter(s) == Counter(t)` | $O(n)$ / $O(1)$ |
| 347 | [`📄 LC 347: Top K Frequent Elements`](./05-hashmap-frequency-map/problems/347-top-k-frequent-elements.md) | [`💻 347-top-k-frequent-elements.py`](./05-hashmap-frequency-map/problems/347-top-k-frequent-elements.py) | Bucket Sort | Index buckets by frequency, scan from back | $O(n)$ / $O(n)$ |
| 560 | [`📄 LC 560: Subarray Sum Equals K`](./05-hashmap-frequency-map/problems/560-subarray-sum-equals-k.md) | [`💻 560-subarray-sum-equals-k.py`](./05-hashmap-frequency-map/problems/560-subarray-sum-equals-k.py) | Prefix + Map | Seed `{0: 1}`; count past `running - k` | $O(n)$ / $O(n)$ |

---

### 02. Prefix Sum

> **Folder:** [📂 `04-prefix-sum`](./04-prefix-sum/README.md) | **Implemented:** 1 Problem *(+ LC 560 in HashMap)*
> **Analogy Anchor:** Piggy bank nightly total notebook (`prefix[R+1] - prefix[L]`) & Two Flashlights in a dark hallway (`left_beam * right_beam`).
> **When NOT to Use:** If the array keeps **changing/updating** between queries (rewriting the whole notebook costs $O(N)$ per update — use Segment Tree / Fenwick Tree instead).

#### 📝 Pseudocode & Clean Algorithms to Revise

**Sample 1: Piggy Bank Notebook (Static Range Sum in $O(1)$)**
```text
PSEUDOCODE:
1. Build prefix array of length N + 1 with prefix[0] = 0 (Day 0!).
2. For each index i: prefix[i + 1] = prefix[i] + nums[i].
3. Sum of slice [L .. R] = prefix[R + 1] - prefix[L].
```
```python
def build_prefix(nums: list[int]) -> list[int]:
    prefix = [0] * (len(nums) + 1)
    for i, x in enumerate(nums):
        prefix[i + 1] = prefix[i] + x
    return prefix

def range_sum(prefix: list[int], left: int, right: int) -> int:
    return prefix[right + 1] - prefix[left]
```

**Sample 2: Prefix Sum + HashMap (`560. Subarray Sum Equals K` — Works with NEGATIVES!)**
```text
PSEUDOCODE:
1. Seed past_totals = {0: 1}  (CRITICAL: handles subarrays starting at index 0!)
2. Walk each number x:
       running_total += x
       count += past_totals.get(running_total - k, 0)
       past_totals[running_total] += 1
```
```python
def subarray_sum_equals_k(nums: list[int], k: int) -> int:
    past_totals = {0: 1}
    running_total = 0
    count = 0

    for x in nums:
        running_total += x
        count += past_totals.get(running_total - k, 0)
        past_totals[running_total] = past_totals.get(running_total, 0) + 1

    return count
```

**Sample 3: Two Flashlights — No Division, $O(1)$ Extra Space (`238. Product of Array Except Self`)**
```python
def product_except_self(nums: list[int]) -> list[int]:
    n = len(nums)
    result = [1] * n

    # Pass 1: Left flashlight (product of everyone strictly to the left)
    left_beam = 1
    for i in range(n):
        result[i] = left_beam
        left_beam *= nums[i]

    # Pass 2: Right flashlight (multiply by everyone strictly to the right)
    right_beam = 1
    for i in range(n - 1, -1, -1):
        result[i] *= right_beam
        right_beam *= nums[i]

    return result
```

#### 📂 Repo Problem Index (1 Problem)

| # | Problem (.md) | Solution (.py) | Sub-Pattern | Key Invariant | Time / Space |
| :-: | :--- | :--- | :--- | :--- | :-: |
| 238 | [`📄 LC 238: Product of Array Except Self`](./04-prefix-sum/problems/238-product-of-array-except-self.md) | [`💻 238-product-of-array-except-self.py`](./04-prefix-sum/problems/238-product-of-array-except-self.py) | Two Flashlights | Left-to-right prefix into `res`, right-to-left suffix multiply | $O(n)$ / $O(1)$ |

---

### 03. Two Pointers

> **Folder:** [📂 `01-two-pointers`](./01-two-pointers/README.md) | **Implemented:** 16 Problems
> **Analogy Anchor:** Two hands squeezing a sorted toy shelf, Scout & Stacker cleaning a Lego shelf in-place, and Dijkstra's 3-zone Dutch Flag rug.
> **When NOT to Use:** Unsorted array where you must return **original indices** (`1. Two Sum` $\implies$ use HashMap!).

#### 🏆 Named Algorithms & Iconic Families in This Section
* **Dutch National Flag Algorithm (`75. Sort Colors` — Edsger Dijkstra):** Sort 3 values (`0, 1, 2`) in ONE pass & $O(1)$ space using 3 zones (`low`, `mid`, `high`). **CRITICAL TRAP:** When swapping `nums[mid] == 2` with `nums[high]`, do **NOT** increment `mid` because the incoming element from `high` is uninspected!
* **K-Sum Ladder (`2Sum → 3Sum → 4Sum`):** `167` (Pin 0 + 2P) $\to$ `15` (Sort + Pin 1 + 2P) $\to$ `18` (Sort + Pin 2 + 2P). Secret weapon: **Skip Twin Brothers** (`if i > 0 and nums[i] == nums[i - 1]: continue`)!
* **Water Twins (`11` vs `42`):**
  * **`11. Container With Most Water`:** Single tank between 2 walls $\implies$ always move the **shorter wall** inward.
  * **`42. Trapping Rain Water`:** Puddle above each bar = $\min(\text{left\_max}, \text{right\_max}) - \text{height}$ $\implies$ always process whichever side currently has the **smaller max wall**!

#### 📝 Pseudocode & Clean Algorithms to Revise

**Sample 1: Opposite-Ends Convergence (`167. Two Sum II`)**
```python
def two_sum_sorted(nums: list[int], target: int) -> list[int]:
    left, right = 0, len(nums) - 1

    while left < right:
        curr = nums[left] + nums[right]
        if curr == target:
            return [left + 1, right + 1]
        elif curr < target:
            left += 1                 # Sum too small -> need bigger left
        else:
            right -= 1                # Sum too big -> need smaller right
    return []
```

**Sample 2: Scout & Stacker — In-Place Read/Write (`26` / `80` / `283`)**
```text
PSEUDOCODE:
1. slow = 0 (next clean write slot)
2. For fast from 0 to N - 1:
       if nums[fast] is valid to keep:
           write/swap nums[fast] into nums[slow]
           slow += 1
3. Return slow (new clean length)
```
```python
def remove_duplicates_at_most_k(nums: list[int], k: int = 1) -> int:
    # Works for LC 26 (k=1) AND LC 80 (k=2)!
    write = 0
    for read in range(len(nums)):
        if write < k or nums[read] != nums[write - k]:
            nums[write] = nums[read]
            write += 1
    return write
```

**Sample 3: Named Algorithm — Dutch National Flag (`75. Sort Colors`)**
```text
ZONES: [0 .. low-1] = 0s | [low .. mid-1] = 1s | [mid .. high] = ??? | [high+1 .. end] = 2s
```
```python
def sort_colors(nums: list[int]) -> None:
    low, mid, high = 0, 0, len(nums) - 1

    while mid <= high:
        if nums[mid] == 0:
            nums[low], nums[mid] = nums[mid], nums[low]
            low += 1
            mid += 1
        elif nums[mid] == 1:
            mid += 1
        else:  # nums[mid] == 2
            nums[mid], nums[high] = nums[high], nums[mid]
            high -= 1                 # Do NOT increment mid! Inspect swapped item next!
```

**Sample 4: Iconic Family — `15. 3Sum` (Sort + Pin + Skip Twins + Two Hands)**
```python
def three_sum(nums: list[int]) -> list[list[int]]:
    nums.sort()
    res = []

    for i in range(len(nums) - 2):
        if i > 0 and nums[i] == nums[i - 1]:
            continue                  # Skip twin brother for outer pin!

        left, right = i + 1, len(nums) - 1
        while left < right:
            total = nums[i] + nums[left] + nums[right]
            if total == 0:
                res.append([nums[i], nums[left], nums[right]])
                left += 1
                while left < right and nums[left] == nums[left - 1]:
                    left += 1         # Skip twin brother for left hand!
            elif total < 0:
                left += 1
            else:
                right -= 1
    return res
```

**Sample 5: Hard Boss — `42. Trapping Rain Water` ($O(1)$ Space)**
```python
def trap(height: list[int]) -> int:
    if not height:
        return 0

    left, right = 0, len(height) - 1
    left_max, right_max = height[left], height[right]
    water = 0

    while left < right:
        if left_max < right_max:
            left += 1
            left_max = max(left_max, height[left])
            water += left_max - height[left]
        else:
            right -= 1
            right_max = max(right_max, height[right])
            water += right_max - height[right]

    return water
```

#### 📂 Repo Problem Index (16 Problems)

| # | Problem (.md) | Solution (.py) | Sub-Pattern | Key Invariant | Time / Space |
| :-: | :--- | :--- | :--- | :--- | :-: |
| 11 | [`📄 LC 11: Container With Most Water`](./01-two-pointers/problems/11-container-with-most-water.md) | [`💻 11-container-with-most-water.py`](./01-two-pointers/problems/11-container-with-most-water.py) | Two Walls | Always move the **shorter** wall inward | $O(n)$ / $O(1)$ |
| 15 | [`📄 LC 15: 3Sum`](./01-two-pointers/problems/15-3sum.md) | [`💻 15-3sum.py`](./01-two-pointers/problems/15-3sum.py) | Pin 1 + 2P | Sort + pin `i` + 2P + skip twins | $O(n^2)$ / $O(1)$ |
| 16 | [`📄 LC 16: 3Sum Closest`](./01-two-pointers/problems/16-3sum-closest.md) | [`💻 16-3sum-closest.py`](./01-two-pointers/problems/16-3sum-closest.py) | Pin 1 + 2P | Minimize `abs(total - target)` | $O(n^2)$ / $O(1)$ |
| 18 | [`📄 LC 18: 4Sum`](./01-two-pointers/problems/18-4sum.md) | [`💻 18-4sum.py`](./01-two-pointers/problems/18-4sum.py) | Pin 2 + 2P | Sort + 2 nested pins + 2P + skip twins | $O(n^3)$ / $O(1)$ |
| 19 | [`📄 LC 19: Remove Nth Node From End`](./01-two-pointers/problems/19-remove-nth-node-from-end-of-list.md) | [`💻 19-remove-nth-node-from-end-of-list.py`](./01-two-pointers/problems/19-remove-nth-node-from-end-of-list.py) | Fixed Gap | Dummy head; advance `fast` by $N+1$, then walk both | $O(n)$ / $O(1)$ |
| 26 | [`📄 LC 26: Remove Duplicates Sorted`](./01-two-pointers/problems/26-remove-duplicates-from-sorted-array.md) | [`💻 26-remove-duplicates-from-sorted-array.py`](./01-two-pointers/problems/26-remove-duplicates-from-sorted-array.py) | Scout & Stacker | Write when `nums[fast] != nums[slow]` | $O(n)$ / $O(1)$ |
| 27 | [`📄 LC 27: Remove Element`](./01-two-pointers/problems/27-remove-element.md) | [`💻 27-remove-element.py`](./01-two-pointers/problems/27-remove-element.py) | Scout & Stacker | Keep `nums[fast] != val` at `nums[slow]` | $O(n)$ / $O(1)$ |
| 42 | [`📄 LC 42: Trapping Rain Water`](./01-two-pointers/problems/42-trapping-rain-water.md) | [`💻 42-trapping-rain-water.py`](./01-two-pointers/problems/42-trapping-rain-water.py) | Rooftop Puddles | Process smaller side of `left_max` vs `right_max` | $O(n)$ / $O(1)$ |
| 75 | [`📄 LC 75: Sort Colors`](./01-two-pointers/problems/75-sort-colors.md) | [`💻 75-sort-colors.py`](./01-two-pointers/problems/75-sort-colors.py) | **Dutch Flag** | 3-way partition; hold `mid` after swapping with `high` | $O(n)$ / $O(1)$ |
| 80 | [`📄 LC 80: Remove Duplicates II`](./01-two-pointers/problems/80-remove-duplicates-from-sorted-array-ii.md) | [`💻 80-remove-duplicates-from-sorted-array-ii.py`](./01-two-pointers/problems/80-remove-duplicates-from-sorted-array-ii.py) | K-Lookback | Allow 2 copies: check `nums[fast] != nums[slow - 2]` | $O(n)$ / $O(1)$ |
| 125 | [`📄 LC 125: Valid Palindrome`](./01-two-pointers/problems/125-valid-palindrome.md) | [`💻 125-valid-palindrome.py`](./01-two-pointers/problems/125-valid-palindrome.py) | Opposite Ends | Skip non-alnum; compare lowercased ends | $O(n)$ / $O(1)$ |
| 167 | [`📄 LC 167: Two Sum II`](./01-two-pointers/problems/167-two-sum-ii-input-array-is-sorted.md) | [`💻 167-two-sum-ii-input-array-is-sorted.py`](./01-two-pointers/problems/167-two-sum-ii-input-array-is-sorted.py) | Toy Shelf | Too big $\implies R{-}{-}$; too small $\implies L{+}{+}$ | $O(n)$ / $O(1)$ |
| 283 | [`📄 LC 283: Move Zeroes`](./01-two-pointers/problems/283-move-zeroes.md) | [`💻 283-move-zeroes.py`](./01-two-pointers/problems/283-move-zeroes.py) | Swap Stacker | Swap non-zero into `slow`, step `slow` right | $O(n)$ / $O(1)$ |
| 344 | [`📄 LC 344: Reverse String`](./01-two-pointers/problems/344-reverse-string.md) | [`💻 344-reverse-string.py`](./01-two-pointers/problems/344-reverse-string.py) | Opposite Swap | Swap `s[L]` & `s[R]` inward until $L \ge R$ | $O(n)$ / $O(1)$ |
| 345 | [`📄 LC 345: Reverse Vowels`](./01-two-pointers/problems/345-reverse-vowels-of-a-string.md) | [`💻 345-reverse-vowels-of-a-string.py`](./01-two-pointers/problems/345-reverse-vowels-of-a-string.py) | Vowel Swap | Move ends inward until both touch vowels, then swap | $O(n)$ / $O(n)$ |
| 680 | [`📄 LC 680: Valid Palindrome II`](./01-two-pointers/problems/680-valid-palindrome-ii.md) | [`💻 680-valid-palindrome-ii.py`](./01-two-pointers/problems/680-valid-palindrome-ii.py) | 1-Delete | First mismatch $\implies$ check `s[L+1..R]` OR `s[L..R-1]` | $O(n)$ / $O(1)$ |

---

### 04. Sliding Window

> **Folder:** [📂 `02-sliding-window`](./02-sliding-window/README.md) | **Implemented:** 15 Problems
> **Analogy Anchor:** Cardboard candy frame (+1 right, -1 left) & Hungry Caterpillar (eat right, shrink tail when tummy aches!).
> **When NOT to Use:** Subarray sums containing **negative numbers** (shrinking left can increase the sum $\implies$ switch to **Prefix Sum + HashMap**!).

#### 🏆 Iconic Problem Recap: Stock I (`121`) vs. Stock II (`122`)
* **Stock I (`121` — Sliding Window):** Only **ONE** buy & sell allowed. Keep `buy` at the cheapest day seen so far; if `prices[sell] < prices[buy]`, **teleport `buy = sell`**!
* **Stock II (`122` — Greedy, see Section 08):** Unlimited trades $\implies$ pocket EVERY uphill step (`prices[i] - prices[i-1] > 0`).

#### 📝 Pseudocode & Clean Algorithms to Revise

**Sample 1: Fixed-Size Cardboard Frame (`643` / `1343` / `1456`)**
```python
def fixed_window_max_sum(nums: list[int], k: int) -> int:
    window_sum = sum(nums[:k])
    best = window_sum

    for right in range(k, len(nums)):
        window_sum += nums[right]         # +1 item entering right
        window_sum -= nums[right - k]     # -1 item leaving left
        best = max(best, window_sum)

    return best
```

**Sample 2: Variable Window — LONGEST Valid (`3` / `904` / `1004` / `1493`)**
```text
KEY RULE: Record best AFTER the while-shrink loop (once the window is healthy again!).
```
```python
def longest_valid_window(s: str) -> int:
    left = 0
    window = {}
    best = 0

    for right in range(len(s)):
        # 1. Expand head
        window[s[right]] = window.get(s[right], 0) + 1

        # 2. Shrink tail while rule is BROKEN
        while window_is_invalid(window):
            window[s[left]] -= 1
            if window[s[left]] == 0:
                del window[s[left]]
            left += 1

        # 3. Record answer AFTER shrinking (guaranteed valid!)
        best = max(best, right - left + 1)

    return best
```

**Sample 3: Variable Window — SHORTEST Valid (`209` / `76`)**
```text
KEY RULE: Record best INSIDE the while-shrink loop (keep squeezing while still valid!).
```
```python
def min_subarray_len(target: int, nums: list[int]) -> int:
    left = 0
    curr_sum = 0
    best = float("inf")

    for right, x in enumerate(nums):
        curr_sum += x
        while curr_sum >= target:         # Valid! Squeeze as tight as possible!
            best = min(best, right - left + 1)
            curr_sum -= nums[left]
            left += 1

    return 0 if best == float("inf") else best
```

**Sample 4: Hard Boss — Exact Frequency Matching (`76. Minimum Window Substring`)**
```python
from collections import Counter

def min_window(s: str, t: str) -> str:
    if not s or not t:
        return ""

    need_counts = Counter(t)
    window_counts = {}
    have, need = 0, len(need_counts)
    best_span, best_len = (-1, -1), float("inf")
    left = 0

    for right, ch in enumerate(s):
        window_counts[ch] = window_counts.get(ch, 0) + 1
        if ch in need_counts and window_counts[ch] == need_counts[ch]:
            have += 1

        while have == need:
            if (right - left + 1) < best_len:
                best_span = (left, right)
                best_len = right - left + 1

            out_ch = s[left]
            window_counts[out_ch] -= 1
            if out_ch in need_counts and window_counts[out_ch] < need_counts[out_ch]:
                have -= 1
            left += 1

    l, r = best_span
    return "" if best_len == float("inf") else s[l : r + 1]
```

**Sample 5: Stock I (`121. Best Time to Buy and Sell Stock`)**
```python
def max_profit_one_trade(prices: list[int]) -> int:
    buy = 0
    best_profit = 0

    for sell in range(1, len(prices)):
        if prices[sell] < prices[buy]:
            buy = sell                    # Cheaper day found -> teleport buy!
        else:
            best_profit = max(best_profit, prices[sell] - prices[buy])

    return best_profit
```

#### 📂 Repo Problem Index (15 Problems)

| # | Problem (.md) | Solution (.py) | Sub-Pattern | Key Invariant | Time / Space |
| :-: | :--- | :--- | :--- | :--- | :-: |
| 3 | [`📄 LC 3: Longest Substring No Repeats`](./02-sliding-window/problems/3-longest-substring-without-repeating-characters.md) | [`💻 3-longest-substring-without-repeating-characters.py`](./02-sliding-window/problems/3-longest-substring-without-repeating-characters.py) | Longest Variable | Shrink `L` past duplicate (or jump via `last_seen`) | $O(n)$ / $O(k)$ |
| 76 | [`📄 LC 76: Minimum Window Substring`](./02-sliding-window/problems/76-minimum-window-substring.md) | [`💻 76-minimum-window-substring.py`](./02-sliding-window/problems/76-minimum-window-substring.py) | Shortest Match | Track `have == need`; shrink while satisfied | $O(n)$ / $O(m)$ |
| 121 | [`📄 LC 121: Buy & Sell Stock I`](./02-sliding-window/problems/121-best-time-to-buy-and-sell-stock.md) | [`💻 121-best-time-to-buy-and-sell-stock.py`](./02-sliding-window/problems/121-best-time-to-buy-and-sell-stock.py) | **Stock I** | Teleport `buy = sell` on cheaper day | $O(n)$ / $O(1)$ |
| 209 | [`📄 LC 209: Minimum Size Subarray Sum`](./02-sliding-window/problems/209-minimum-size-subarray-sum.md) | [`💻 209-minimum-size-subarray-sum.py`](./02-sliding-window/problems/209-minimum-size-subarray-sum.py) | Shortest Variable | Record min **inside** `while curr_sum >= target` | $O(n)$ / $O(1)$ |
| 438 | [`📄 LC 438: Find All Anagrams`](./02-sliding-window/problems/438-find-all-anagrams-in-a-string.md) | [`💻 438-find-all-anagrams-in-a-string.py`](./02-sliding-window/problems/438-find-all-anagrams-in-a-string.py) | Fixed Freq Match | Match 26-letter counts over fixed frame `len(p)` | $O(n)$ / $O(1)$ |
| 567 | [`📄 LC 567: Permutation in String`](./02-sliding-window/problems/567-permutation-in-string.md) | [`💻 567-permutation-in-string.py`](./02-sliding-window/problems/567-permutation-in-string.py) | Fixed Freq Match | Return `True` when 26-char `matches == 26` | $O(n)$ / $O(1)$ |
| 643 | [`📄 LC 643: Max Average Subarray I`](./02-sliding-window/problems/643-maximum-average-subarray-i.md) | [`💻 643-maximum-average-subarray-i.py`](./02-sliding-window/problems/643-maximum-average-subarray-i.py) | Fixed Frame | Track max sum of size `k`, divide by `k` at end | $O(n)$ / $O(1)$ |
| 713 | [`📄 LC 713: Subarray Product < K`](./02-sliding-window/problems/713-subarray-product-less-than-k.md) | [`💻 713-subarray-product-less-than-k.py`](./02-sliding-window/problems/713-subarray-product-less-than-k.py) | Subarray Count | Divide out `nums[L]` while `prod >= k`; add `R - L + 1` | $O(n)$ / $O(1)$ |
| 904 | [`📄 LC 904: Fruit Into Baskets`](./02-sliding-window/problems/904-fruit-into-baskets.md) | [`💻 904-fruit-into-baskets.py`](./02-sliding-window/problems/904-fruit-into-baskets.py) | At Most 2 Types | Shrink `L` while `len(baskets) > 2` | $O(n)$ / $O(1)$ |
| 1004 | [`📄 LC 1004: Max Consecutive Ones III`](./02-sliding-window/problems/1004-max-consecutive-ones-iii.md) | [`💻 1004-max-consecutive-ones-iii.py`](./02-sliding-window/problems/1004-max-consecutive-ones-iii.py) | At Most K Zeros | Shrink `L` while zero count $> k$ | $O(n)$ / $O(1)$ |
| 1343 | [`📄 LC 1343: Sub-arrays Size K >= Thresh`](./02-sliding-window/problems/1343-number-of-sub-arrays-of-size-k-and-average-greater-than-or-equal-to-threshold.md) | [`💻 1343-number-of-sub-arrays-of-size-k-and-average-greater-than-or-equal-to-threshold.py`](./02-sliding-window/problems/1343-number-of-sub-arrays-of-size-k-and-average-greater-than-or-equal-to-threshold.py) | Fixed Frame | Check `win_sum >= k * threshold` | $O(n)$ / $O(1)$ |
| 1456 | [`📄 LC 1456: Max Vowels in Substring K`](./02-sliding-window/problems/1456-maximum-number-of-vowels-in-a-substring-of-given-length.md) | [`💻 1456-maximum-number-of-vowels-in-a-substring-of-given-length.py`](./02-sliding-window/problems/1456-maximum-number-of-vowels-in-a-substring-of-given-length.py) | Fixed Frame | +1 if right is vowel, -1 if left leaving is vowel | $O(n)$ / $O(1)$ |
| 1493 | [`📄 LC 1493: Longest 1s Delete 1`](./02-sliding-window/problems/1493-longest-subarray-of-1s-after-deleting-one-element.md) | [`💻 1493-longest-subarray-of-1s-after-deleting-one-element.py`](./02-sliding-window/problems/1493-longest-subarray-of-1s-after-deleting-one-element.py) | At Most 1 Zero | Same as `1004` with $k=1$; return `max(R - L)` | $O(n)$ / $O(1)$ |
| 1876 | [`📄 LC 1876: Substrings Size 3 Distinct`](./02-sliding-window/problems/1876-substrings-of-size-three-with-distinct-characters.md) | [`💻 1876-substrings-of-size-three-with-distinct-characters.py`](./02-sliding-window/problems/1876-substrings-of-size-three-with-distinct-characters.py) | Fixed ($k=3$) | Check all 3 adjacent chars are distinct | $O(n)$ / $O(1)$ |
| 2461 | [`📄 LC 2461: Max Sum Distinct Subarrays K`](./02-sliding-window/problems/2461-maximum-sum-of-distinct-subarrays-with-length-k.md) | [`💻 2461-maximum-sum-of-distinct-subarrays-with-length-k.py`](./02-sliding-window/problems/2461-maximum-sum-of-distinct-subarrays-with-length-k.py) | Fixed + Map | Valid frame only when `len(freq) == k` | $O(n)$ / $O(k)$ |

---

## Block 2: Pointer Mastery & Smart Searching

---

### 05. Fast & Slow Pointers

> **Folder:** [📂 `03-fast-slow-pointers`](./03-fast-slow-pointers/README.md) | **Implemented:** 4 Problems
> **Analogy Anchor:** 🐢 Tortoise (1x) & 🐇 Hare (2x) — Hare hits 100% when Tortoise hits 50%; on a loop, Hare closes the gap by 1 per turn.
> **When NOT to Use:** Plain arrays (middle is just `arr[len(arr) // 2]`!) unless `O(1)` space duplicate detection is forced (`287`).

#### 🏆 Named Algorithm Recap: Floyd's Cycle-Finding Algorithm (`141`, `142`, `287`)
* **Phase 1 (Detect Loop):** Move `slow` by 1, `fast` by 2. If `fast` hits `None` $\implies$ straight road (no cycle). If `slow == fast` $\implies$ collision inside loop!
* **Phase 2 (Find Exact Entrance Gate):** Let runway = $A$, gate-to-collision = $B$, collision-to-gate = $C$. Since $2(A + B) = A + 2B + C \implies A = C$! Reset `slow = head`, leave `fast` at collision, walk **both at speed 1** $\implies$ they collide right at the **Gate**!

#### 📝 Pseudocode & Clean Algorithms to Revise

**Sample 1: Floyd's Cycle + Entrance Gate (`141` & `142`)**
```python
def detect_cycle_entrance(head):
    slow = fast = head

    # Phase 1: Wait for collision (ALWAYS check both fast and fast.next!)
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow == fast:
            # Phase 2: Reset slow to head; walk both 1 step -> meet at Gate!
            slow = head
            while slow != fast:
                slow = slow.next
                fast = fast.next
            return slow

    return None
```

**Sample 2: 50% Halfway Midpoint (`876. Middle of Linked List`)**
```python
def middle_node(head):
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
    return slow                       # Even length -> returns 2nd middle node
```

**Sample 3: Implicit Array Cycle (`287. Find the Duplicate Number` — $O(1)$ Space)**
```python
def find_duplicate(nums: list[int]) -> int:
    # Treat each value as a next-pointer: node -> nums[node]
    slow = fast = nums[0]

    while True:
        slow = nums[slow]
        fast = nums[nums[fast]]
        if slow == fast:
            break

    slow = nums[0]
    while slow != fast:
        slow = nums[slow]
        fast = nums[fast]
    return slow
```

#### 📂 Repo Problem Index (4 Problems)

| # | Problem (.md) | Solution (.py) | Sub-Pattern | Key Invariant | Time / Space |
| :-: | :--- | :--- | :--- | :--- | :-: |
| 141 | [`📄 LC 141: Linked List Cycle`](./03-fast-slow-pointers/problems/141-linked-list-cycle.md) | [`💻 141-linked-list-cycle.py`](./03-fast-slow-pointers/problems/141-linked-list-cycle.py) | **Floyd's Phase 1** | Collision $\implies$ cycle; `None` $\implies$ no cycle | $O(n)$ / $O(1)$ |
| 142 | [`📄 LC 142: Linked List Cycle II`](./03-fast-slow-pointers/problems/142-linked-list-cycle-ii.md) | [`💻 142-linked-list-cycle-ii.py`](./03-fast-slow-pointers/problems/142-linked-list-cycle-ii.py) | **Floyd's Phase 2** | Reset `slow = head`, walk 1x + 1x $\implies$ Gate ($A = C$) | $O(n)$ / $O(1)$ |
| 287 | [`📄 LC 287: Find Duplicate Number`](./03-fast-slow-pointers/problems/287-find-the-duplicate-number.md) | [`💻 287-find-the-duplicate-number.py`](./03-fast-slow-pointers/problems/287-find-the-duplicate-number.py) | Implicit Cycle | Follow `x = nums[x]`; Floyd's Gate = duplicate | $O(n)$ / $O(1)$ |
| 876 | [`📄 LC 876: Middle of Linked List`](./03-fast-slow-pointers/problems/876-middle-of-the-linked-list.md) | [`💻 876-middle-of-the-linked-list.py`](./03-fast-slow-pointers/problems/876-middle-of-the-linked-list.py) | 50% Midpoint | When `fast` hits tail, `slow` is at midpoint | $O(n)$ / $O(1)$ |

---

### 06. Binary Search

> **Folder:** [📂 `03-binary-search`](./03-binary-search/README.md) | **Implemented:** 5 Problems
> **Analogy Anchor:** Rip dictionary in half, or find the VERY FIRST glowing lightbulb in `[❌, ❌, ❌, ✅, ✅, ✅]`.
> **When NOT to Use:** Unsorted data with no monotonic `[False...True]` split, or Linked Lists (no random middle jump!).

#### 📝 Pseudocode & Clean Algorithms to Revise

**Sample 1: Exact Match (`704` / `374`)**
```python
def binary_search_exact(nums: list[int], target: int) -> int:
    left, right = 0, len(nums) - 1

    while left <= right:
        mid = left + (right - left) // 2
        if nums[mid] == target:
            return mid
        elif nums[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
    return -1
```

**Sample 2: Lightbulb Switch-Point / Answer Space (`35` / `69` / `875. Koko Bananas`)**
```text
PSEUDOCODE (Finding FIRST True in [False, False, ..., True, True]):
1. Set left = min_possible, right = max_possible, ans = right.
2. While left <= right:
       mid = left + (right - left) // 2
       if is_valid(mid):      # Lightbulb ON -> save answer, try EVEN SMALLER!
           ans = mid
           right = mid - 1
       else:                  # Lightbulb OFF -> throw away left half!
           left = mid + 1
3. Return ans.
```
```python
def find_first_valid(low: int, high: int, is_valid) -> int:
    left, right = low, high
    ans = high

    while left <= right:
        mid = left + (right - left) // 2
        if is_valid(mid):
            ans = mid
            right = mid - 1           # Try finding an earlier/smaller valid answer
        else:
            left = mid + 1
    return ans
```

**Sample 3: Rotated Sorted Array (`33. Search in Rotated Sorted Array`)**
```text
AHA INSIGHT: At any mid, AT LEAST ONE HALF (left..mid OR mid..right) is 100% cleanly sorted!
Check if target falls inside the sorted half; if yes, go there; else go to the other half!
```
```python
def search_rotated(nums: list[int], target: int) -> int:
    left, right = 0, len(nums) - 1

    while left <= right:
        mid = left + (right - left) // 2
        if nums[mid] == target:
            return mid

        # Check which half is strictly sorted
        if nums[left] <= nums[mid]:       # Left half is sorted
            if nums[left] <= target < nums[mid]:
                right = mid - 1
            else:
                left = mid + 1
        else:                             # Right half is sorted
            if nums[mid] < target <= nums[right]:
                left = mid + 1
            else:
                right = mid - 1
    return -1
```

#### 📂 Repo Problem Index (5 Problems)

| # | Problem (.md) | Solution (.py) | Sub-Pattern | Key Invariant | Time / Space |
| :-: | :--- | :--- | :--- | :--- | :-: |
| 35 | [`📄 LC 35: Search Insert Position`](./03-binary-search/problems/35-search-insert-position.md) | [`💻 35-search-insert-position.py`](./03-binary-search/problems/35-search-insert-position.py) | Lightbulb Boundary | First `nums[mid] >= target`; `L` lands on insert spot | $O(\log n)$ / $O(1)$ |
| 69 | [`📄 LC 69: Sqrt(x)`](./03-binary-search/problems/69-sqrtx.md) | [`💻 69-sqrtx.py`](./03-binary-search/problems/69-sqrtx.py) | Answer Space | Last `mid` where `mid * mid <= x` | $O(\log x)$ / $O(1)$ |
| 374 | [`📄 LC 374: Guess Number`](./03-binary-search/problems/374-guess-number-higher-or-lower.md) | [`💻 374-guess-number-higher-or-lower.py`](./03-binary-search/problems/374-guess-number-higher-or-lower.py) | Interactive BS | Halve `[1..n]` using `-1` / `1` feedback | $O(\log n)$ / $O(1)$ |
| 704 | [`📄 LC 704: Binary Search`](./03-binary-search/problems/704-binary-search.md) | [`💻 704-binary-search.py`](./03-binary-search/problems/704-binary-search.py) | Exact Match | Textbook `while L <= R` halving | $O(\log n)$ / $O(1)$ |
| 1351 | [`📄 LC 1351: Count Negatives Matrix`](./03-binary-search/problems/1351-count-negative-numbers-in-a-sorted-matrix.md) | [`💻 1351-count-negative-numbers-in-a-sorted-matrix.py`](./03-binary-search/problems/1351-count-negative-numbers-in-a-sorted-matrix.py) | Staircase / Row BS | Walk staircase from top-right or BS per row | $O(m+n)$ / $O(1)$ |

---

### 07. Intervals

> **Folder:** [📂 `11-intervals`](./11-intervals/README.md) | **Core Revision Pattern**
> **Analogy Anchor:** Always sort messy sticky notes first! **Start-sort** to merge, **End-sort** for Activity Selection, **+1 / -1 Door Clicker** for Sweep Line.
> **Boundary Trap:** Does `[1, 3]` touching `[3, 5]` clash? **Merge (`56`):** YES, glue them (`<=`). **Meeting Rooms / Activity Selection (`253`, `435`):** NO, reuse room (`>=` is fine; Sweep Line puts `-1` BEFORE `+1` on ties!).

#### 🏆 Named Algorithms in This Section
1. **Activity Selection Algorithm (`435`, `452`):** To pick the **maximum non-overlapping events** (or remove the **minimum** overlaps), **ALWAYS sort by END time** — picking whichever finishes earliest leaves maximum room!
2. **Sweep Line Algorithm (`253. Meeting Rooms II`):** Turn `[start, end]` into `(start, +1)` and `(end, -1)` events, sort chronologically (ties process `-1` before `+1`), and track peak active count!

#### 📝 Pseudocode & Clean Algorithms to Revise

**Sample 1: Merge Overlapping Intervals — Sort by START (`56`)**
```python
def merge_intervals(intervals: list[list[int]]) -> list[list[int]]:
    intervals.sort(key=lambda x: x[0])    # Sort by START
    merged = [intervals[0]]

    for start, end in intervals[1:]:
        if start <= merged[-1][1]:        # Overlaps! Glue together using max()
            merged[-1][1] = max(merged[-1][1], end)
        else:
            merged.append([start, end])

    return merged
```

**Sample 2: Named Algorithm — Activity Selection — Sort by END (`435. Non-Overlapping Intervals`)**
```python
def erase_overlap_intervals(intervals: list[list[int]]) -> int:
    intervals.sort(key=lambda x: x[1])    # Sort by END time!
    removals = 0
    prev_end = float("-inf")

    for start, end in intervals:
        if start >= prev_end:             # No overlap -> keep it!
            prev_end = end
        else:                             # Overlaps -> remove current (ends later!)
            removals += 1

    return removals
```

**Sample 3: Named Algorithm — Sweep Line (`253. Meeting Rooms II`)**
```python
def min_meeting_rooms(intervals: list[list[int]]) -> int:
    events = []
    for start, end in intervals:
        events.append((start, +1))        # Room occupied
        events.append((end, -1))          # Room freed

    events.sort()                         # Python sorts ties by 2nd item: -1 BEFORE +1!

    active = 0
    peak = 0
    for _, delta in events:
        active += delta
        peak = max(peak, active)

    return peak
```

#### 📂 Must-Revise Problems
`252. Meeting Rooms` | `56. Merge Intervals` | `57. Insert Interval` | `435. Non-Overlapping Intervals` (**Activity Selection**) | `452. Min Arrows to Burst Balloons` | `253. Meeting Rooms II` (**Sweep Line**)

---

### 08. Greedy

> **Folder:** [📂 `10-greedy`](./10-greedy/README.md) | **Core Revision Pattern**
> **Analogy Anchor:** Grab the best-looking choice RIGHT NOW—**unless** you can invent an **Alien Coins (`[1, 3, 4]` for `6`)** counter-example!
> **When NOT to Use:** Anytime a greedy choice today can trap your future self (like `322. Coin Change`, `0/1 Knapsack`, or `House Robber` $\implies$ use **Dynamic Programming**!).

#### 🏆 Named Algorithms & Iconic Problems in This Section
* **Kadane's Algorithm (`53. Maximum Subarray`):** *Broke Backpacker* — if your running backpack total drops below `0` (debt!), throw it away and start fresh at the current number!
* **Best Time to Buy & Sell Stock II (`122`):** Unlimited trades $\implies$ collect EVERY uphill jump (`prices[i] > prices[i - 1]`).

#### 📝 Pseudocode & Clean Algorithms to Revise

**Sample 1: Named Algorithm — Kadane's Algorithm (`53. Maximum Subarray`)**
```text
PSEUDOCODE:
1. backpack = best = nums[0]
2. For each number x from index 1 to N - 1:
       backpack = max(x, backpack + x)   # Drop debt OR extend profit
       best = max(best, backpack)
3. Return best.
```
```python
def max_subarray(nums: list[int]) -> int:
    backpack = nums[0]
    best = nums[0]

    for x in nums[1:]:
        backpack = max(x, backpack + x)
        best = max(best, backpack)

    return best
```

**Sample 2: Stock II (`122. Best Time to Buy and Sell Stock II`)**
```python
def max_profit_unlimited(prices: list[int]) -> int:
    profit = 0
    for i in range(1, len(prices)):
        if prices[i] > prices[i - 1]:
            profit += prices[i] - prices[i - 1]
    return profit
```

**Sample 3: Kangaroo Stepping Stones (`55. Jump Game` & `45. Jump Game II`)**
```python
def can_jump(nums: list[int]) -> bool:
    farthest = 0
    for i, power in enumerate(nums):
        if i > farthest:
            return False                  # Stranded before reaching stone i!
        farthest = max(farthest, i + power)
    return True

def min_jumps(nums: list[int]) -> int:
    jumps = 0
    current_end = 0
    farthest = 0
    for i in range(len(nums) - 1):
        farthest = max(farthest, i + nums[i])
        if i == current_end:              # Reached end of current jump wave -> must jump!
            jumps += 1
            current_end = farthest
    return jumps
```

#### 📂 Must-Revise Problems
`455. Assign Cookies` | `122. Buy & Sell Stock II` | `53. Maximum Subarray` (**Kadane's** — in `09-dynamic-programming/`) | `55. Jump Game` | `45. Jump Game II` | `134. Gas Station` | `135. Candy`

---

## Block 3: Specialized Structures & Bits

---

### 09. Monotonic Stack & Deque

> **Folder:** [📂 `06-monotonic-stack`](./06-monotonic-stack/README.md) | **Implemented:** 6 Problems
> **Analogy Anchor:** Waiting bench where newcomers resolve and pop weaker folks (**answers happen AT POP TIME!**); VIP Clubhouse Deque has 2 doors for sliding window max.
> **Two Golden Rules:** (1) **Always store INDICES** on the stack, not values! (2) **Decreasing stack** finds **Next GREATER**; **Increasing stack** finds **Next SMALLER**.

#### 📝 Pseudocode & Clean Algorithms to Revise

**Sample 1: Monotonic Decreasing Stack — Next Greater / Wait Days (`739` / `496`)**
```python
def daily_temperatures(temps: list[int]) -> list[int]:
    ans = [0] * len(temps)
    stack = []                            # Stores INDICES in decreasing temp order

    for today, temp in enumerate(temps):
        while stack and temp > temps[stack[-1]]:
            prev_day = stack.pop()
            ans[prev_day] = today - prev_day
        stack.append(today)

    return ans
```

**Sample 2: Circular Array Trick (`503. Next Greater Element II`)**
```python
def next_greater_circular(nums: list[int]) -> list[int]:
    n = len(nums)
    ans = [-1] * n
    stack = []

    for i in range(2 * n):                # Walk the array TWICE using i % n!
        idx = i % n
        while stack and nums[idx] > nums[stack[-1]]:
            ans[stack.pop()] = nums[idx]
        if i < n:                         # Only push indices during the 1st lap!
            stack.append(idx)

    return ans
```

**Sample 3: Hard Boss — Monotonic Increasing Stack (`84. Largest Rectangle in Histogram`)**
```text
AHA INSIGHT: Append fake 0 to flush remaining bars!
When bar h pops a taller bar: Right Wall = i, Left Wall = stack[-1] (or -1 if empty).
Width = Right Wall - Left Wall - 1.
```
```python
def largest_rectangle_area(heights: list[int]) -> int:
    stack = []                            # Stores INDICES in increasing height order
    best = 0

    for i, h in enumerate(heights + [0]):
        while stack and h < heights[stack[-1]]:
            bar_height = heights[stack.pop()]
            left_wall = stack[-1] if stack else -1
            width = i - left_wall - 1
            best = max(best, bar_height * width)
        stack.append(i)

    return best
```

**Sample 4: Named Pattern — Monotonic Deque (`239. Sliding Window Maximum`)**
```python
from collections import deque

def max_sliding_window(nums: list[int], k: int) -> list[int]:
    dq = deque()                          # Stores INDICES; front dq[0] is ALWAYS max!
    result = []

    for i, x in enumerate(nums):
        while dq and nums[dq[-1]] <= x:
            dq.pop()                      # Back door: kick out weaker folks
        dq.append(i)

        if dq[0] <= i - k:
            dq.popleft()                  # Front door: kick out expired champion

        if i >= k - 1:
            result.append(nums[dq[0]])

    return result
```

#### 📂 Repo Problem Index (6 Problems)

| # | Problem (.md) | Solution (.py) | Sub-Pattern | Key Invariant | Time / Space |
| :-: | :--- | :--- | :--- | :--- | :-: |
| 84 | [`📄 LC 84: Largest Rectangle Histogram`](./06-monotonic-stack/problems/84-largest-rectangle-in-histogram.md) | [`💻 84-largest-rectangle-in-histogram.py`](./06-monotonic-stack/problems/84-largest-rectangle-in-histogram.py) | Increasing Stack | Left wall = `stack[-1]`, Right = `i`; append `[0]` | $O(n)$ / $O(n)$ |
| 239 | [`📄 LC 239: Sliding Window Maximum`](./06-monotonic-stack/problems/239-sliding-window-maximum.md) | [`💻 239-sliding-window-maximum.py`](./06-monotonic-stack/problems/239-sliding-window-maximum.py) | **Monotonic Deque** | Front `dq[0]` is always current window max | $O(n)$ / $O(k)$ |
| 496 | [`📄 LC 496: Next Greater Element I`](./06-monotonic-stack/problems/496-next-greater-element-i.md) | [`💻 496-next-greater-element-i.py`](./06-monotonic-stack/problems/496-next-greater-element-i.py) | Decreasing Stack | Map `popped -> current` on pop | $O(n+m)$ / $O(n)$ |
| 503 | [`📄 LC 503: Next Greater Element II`](./06-monotonic-stack/problems/503-next-greater-element-ii.md) | [`💻 503-next-greater-element-ii.py`](./06-monotonic-stack/problems/503-next-greater-element-ii.py) | Circular Stack | Loop `2 * n` via `i % n`; push only on 1st lap | $O(n)$ / $O(n)$ |
| 739 | [`📄 LC 739: Daily Temperatures`](./06-monotonic-stack/problems/739-daily-temperatures.md) | [`💻 739-daily-temperatures.py`](./06-monotonic-stack/problems/739-daily-temperatures.py) | Index Stack | Wait days = `today - popped_day` | $O(n)$ / $O(n)$ |
| 901 | [`📄 LC 901: Online Stock Span`](./06-monotonic-stack/problems/901-online-stock-span.md) | [`💻 901-online-stock-span.py`](./06-monotonic-stack/problems/901-online-stock-span.py) | Pair Stack | Store `(price, span)`; absorb spans of popped `<= price` | $O(1)$ am. / $O(n)$ |

---

### 10. Heap / Priority Queue

> **Folder:** [📂 `12-heap-priority-queue`](./12-heap-priority-queue/README.md) | **Core Revision Pattern**
> **Analogy Anchor:** Hospital ER Triage Board; **K Largest $\implies$ MIN-Heap of size $K$** (bouncer kicks out smallest!); **Median $\implies$ Balanced Seesaw** (Max-Heap left + Min-Heap right).
> **Python Note:** `heapq` is a **Min-Heap**! For a Max-Heap, negate values (`-x`) on push and pop. **Floyd's `heapq.heapify(arr)`** builds a heap in **$O(N)$** time!

#### 📝 Pseudocode & Clean Algorithms to Revise

**Sample 1: Tiny VIP Table — Top-K Largest (`215. Kth Largest Element`)**
```python
import heapq

def find_kth_largest(nums: list[int], k: int) -> int:
    min_heap = []                         # Size capped at K!

    for x in nums:
        heapq.heappush(min_heap, x)
        if len(min_heap) > k:
            heapq.heappop(min_heap)       # Bouncer kicks out the smallest!

    return min_heap[0]                    # Smallest of top-K = exact Kth largest!
```

**Sample 2: Playground Seesaw — Two-Heaps Streaming Median (`295`)**
```python
import heapq

class MedianFinder:
    def __init__(self):
        self.small = []                   # Max-Heap (store negatives) -> smaller half
        self.large = []                   # Min-Heap                   -> larger half

    def addNum(self, num: int) -> None:
        heapq.heappush(self.small, -num)
        # Ensure max(small) <= min(large)
        heapq.heappush(self.large, -heapq.heappop(self.small))
        # Keep len(small) == len(large) or len(large) + 1
        if len(self.large) > len(self.small):
            heapq.heappush(self.small, -heapq.heappop(self.large))

    def findMedian(self) -> float:
        if len(self.small) > len(self.large):
            return float(-self.small[0])
        return (-self.small[0] + self.large[0]) / 2.0
```

**Sample 3: K-Way Merge (`23. Merge K Sorted Lists`)**
```text
PSEUDOCODE:
1. Push the first node of each non-empty list into a Min-Heap: (node.val, list_index, node).
   (Include list_index as a tie-breaker so Python never tries comparing two ListNodes!)
2. While heap is not empty:
       pop smallest node -> attach to merged tail
       if node.next exists: push (node.next.val, list_index, node.next)
```
```python
import heapq

def merge_k_lists(lists):
    heap = []
    for i, node in enumerate(lists):
        if node:
            heapq.heappush(heap, (node.val, i, node))

    dummy = tail = ListNode(0)
    while heap:
        val, i, node = heapq.heappop(heap)
        tail.next = node
        tail = tail.next
        if node.next:
            heapq.heappush(heap, (node.next.val, i, node.next))

    return dummy.next
```

#### 📂 Must-Revise Problems
`1046. Last Stone Weight` | `703. Kth Largest in Stream` | `215. Kth Largest in Array` | `973. K Closest Points` | `621. Task Scheduler` | `23. Merge K Sorted Lists` | `295. Find Median from Data Stream`

---

### 11. Trie (Prefix Tree)

> **Folder:** [📂 `14-trie`](./14-trie/README.md) | **Core Revision Pattern**
> **Analogy Anchor:** Shared letter hallways starting at a Lobby — ALWAYS mark word endings with a **⭐ Gold Star (`is_end = True`)** so `"ca"` doesn't falsely match `"cat"`!
> **When NOT to Use:** If you ONLY need exact full-word membership checks (no prefixes, no wildcards, no grid pruning) $\implies$ just use a plain `set()`!

#### 📝 Pseudocode & Clean Algorithms to Revise

**Sample 1: Standard Trie (`208. Implement Trie`)**
```python
class TrieNode:
    def __init__(self):
        self.doors = {}                   # char -> TrieNode
        self.is_end = False               # Gold Star flag!

class Trie:
    def __init__(self):
        self.root = TrieNode()

    def insert(self, word: str) -> None:
        curr = self.root
        for ch in word:
            if ch not in curr.doors:
                curr.doors[ch] = TrieNode()
            curr = curr.doors[ch]
        curr.is_end = True

    def search(self, word: str) -> bool:
        node = self._walk(word)
        return node is not None and node.is_end

    def startsWith(self, prefix: str) -> bool:
        return self._walk(prefix) is not None

    def _walk(self, text: str):
        curr = self.root
        for ch in text:
            if ch not in curr.doors:
                return None
            curr = curr.doors[ch]
        return curr
```

**Sample 2: Wildcard `.` Cloning DFS (`211. Add and Search Words`)**
```python
def search_wildcard(node: TrieNode, word: str, i: int = 0) -> bool:
    if i == len(word):
        return node.is_end

    ch = word[i]
    if ch == ".":                         # Try EVERY open door in this room!
        return any(search_wildcard(nxt, word, i + 1) for nxt in node.doors.values())

    if ch not in node.doors:
        return False
    return search_wildcard(node.doors[ch], word, i + 1)
```

#### 📂 Must-Revise Problems
`208. Implement Trie` | `211. Design Add and Search Words` (Wildcard DFS) | `648. Replace Words` | `212. Word Search II` (Grid DFS + Trie Pruning)

---

### 12. Bit Manipulation

> **Folder:** [📂 `15-bit-manipulation`](./15-bit-manipulation/README.md) | **Core Revision Pattern**
> **Analogy Anchor:** Row of ON/OFF light switches (`1` / `0`).

#### 🏆 Named Tricks & Core Identities to Memorize
* **XOR Twin Eraser (`^`):** $x \oplus x = 0$, $x \oplus 0 = x$, order doesn't matter! Vaporizes every duplicate pair in $O(1)$ space!
* **Brian Kernighan's Trick (`n & (n - 1)`):** **ALWAYS zaps the rightmost `1`-bit!**
  * **Power of Two (`231`):** `n > 0 and (n & (n - 1) == 0)` (only 1 glowing bulb!).
  * **Count `1`-Bits (`191`):** Loop `n &= (n - 1)` until `n == 0`, counting zaps!
* **Single-Bit Toolkit (Switch #$k$):** Check `(n >> k) & 1` | Set `n | (1 << k)` | Clear `n & ~(1 << k)` | Flip `n ^ (1 << k)` | Odd/Even `n & 1`.

#### 📝 Pseudocode & Clean Algorithms to Revise

```python
# 1. XOR Twin Eraser (136. Single Number)
def single_number(nums: list[int]) -> int:
    ans = 0
    for x in nums:
        ans ^= x
    return ans

# 2. Brian Kernighan's Bit Zapper (191. Number of 1 Bits)
def hamming_weight(n: int) -> int:
    zaps = 0
    while n:
        n &= (n - 1)                      # Zap rightmost 1-bit!
        zaps += 1
    return zaps

# 3. DP + Right Shift (338. Counting Bits for 0..n)
def count_bits(n: int) -> list[int]:
    bits = [0] * (n + 1)
    for i in range(1, n + 1):
        bits[i] = bits[i >> 1] + (i & 1)  # bits(i // 2) + last switch!
    return bits
```

#### 📂 Must-Revise Problems
`136. Single Number` | `231. Power of Two` | `191. Number of 1 Bits` | `268. Missing Number` | `338. Counting Bits` | `190. Reverse Bits` | `371. Sum of Two Integers`

---

## Block 4: Trees, Graphs & Optimization

---

### 13. BFS / Level-Order

> **Folder:** [📂 `07-bfs-level-order`](./07-bfs-level-order/README.md) | **Implemented:** 9 Problems
> **Analogy Anchor:** Pond ripples via a fair FIFO Queue — **freeze `len(q)`** per ring, **mark visited ON PUSH** (never on pop!), and for **Multi-Source BFS**, drop ALL starting pebbles at $t = 0$!
> **When NOT to Use:** Roads with **different weights/tolls** $\implies$ switch to **Dijkstra's Algorithm**!

#### 📝 Pseudocode & Clean Algorithms to Revise

**Sample 1: Tree Level-Order Rings (`102` / `103` / `199` / `637`)**
```python
from collections import deque

def level_order(root) -> list[list[int]]:
    if not root:
        return []

    q = deque([root])
    rings = []

    while q:
        ring_size = len(q)                # Freeze THIS floor's exact count!
        ring = []
        for _ in range(ring_size):
            node = q.popleft()
            ring.append(node.val)
            if node.left:
                q.append(node.left)
            if node.right:
                q.append(node.right)
        rings.append(ring)

    return rings
```

**Sample 2: Multi-Source Grid BFS (`994. Rotting Oranges` / `542. 01 Matrix` / `1765`)**
```text
PSEUDOCODE:
1. Scan entire grid: enqueue ALL t=0 sources into deque (and mark them visited/dist=0).
2. While queue is not empty:
       ring_size = len(queue)
       for each cell in this ring:
           check 4 neighbors (dr, dc)
           if in-bounds and unvisited:
               MARK VISITED IMMEDIATELY ON ENQUEUE!
               push neighbor into queue
       steps += 1
```
```python
from collections import deque

def multi_source_bfs(grid: list[list[int]]) -> int:
    rows, cols = len(grid), len(grid[0])
    q = deque()
    fresh = 0

    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == 2:
                q.append((r, c))          # Seed ALL rotten oranges at t = 0!
            elif grid[r][c] == 1:
                fresh += 1

    minutes = 0
    while q and fresh > 0:
        for _ in range(len(q)):
            r, c = q.popleft()
            for dr, dc in [(1, 0), (-1, 0), (0, 1), (0, -1)]:
                nr, nc = r + dr, c + dc
                if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == 1:
                    grid[nr][nc] = 2      # Mark visited ON PUSH!
                    fresh -= 1
                    q.append((nr, nc))
        minutes += 1

    return minutes if fresh == 0 else -1
```

#### 📂 Repo Problem Index (9 Problems)

| # | Problem (.md) | Solution (.py) | Sub-Pattern | Key Invariant | Time / Space |
| :-: | :--- | :--- | :--- | :--- | :-: |
| 102 | [`📄 LC 102: Tree Level Order`](./07-bfs-level-order/problems/102-binary-tree-level-order-traversal.md) | [`💻 102-binary-tree-level-order-traversal.py`](./07-bfs-level-order/problems/102-binary-tree-level-order-traversal.py) | Tree Rings | Snapshot `len(q)` per floor | $O(n)$ / $O(n)$ |
| 103 | [`📄 LC 103: Zigzag Level Order`](./07-bfs-level-order/problems/103-binary-tree-zigzag-level-order-traversal.md) | [`💻 103-binary-tree-zigzag-level-order-traversal.py`](./07-bfs-level-order/problems/103-binary-tree-zigzag-level-order-traversal.py) | Alternating Rings | Flip odd rings backward | $O(n)$ / $O(n)$ |
| 127 | [`📄 LC 127: Word Ladder`](./07-bfs-level-order/problems/127-word-ladder.md) | [`💻 127-word-ladder.py`](./07-bfs-level-order/problems/127-word-ladder.py) | State-Space BFS | Wildcard map `h*t -> [hit, hot]` + shortest BFS | $O(M^2 N)$ / $O(M^2 N)$ |
| 199 | [`📄 LC 199: Tree Right Side View`](./07-bfs-level-order/problems/199-binary-tree-right-side-view.md) | [`💻 199-binary-tree-right-side-view.py`](./07-bfs-level-order/problems/199-binary-tree-right-side-view.py) | Last-of-Ring | Keep only the last node in each ring | $O(n)$ / $O(n)$ |
| 433 | [`📄 LC 433: Min Genetic Mutation`](./07-bfs-level-order/problems/433-minimum-genetic-mutation.md) | [`💻 433-minimum-genetic-mutation.py`](./07-bfs-level-order/problems/433-minimum-genetic-mutation.py) | State-Space BFS | Mutate 1 gene (`A/C/G/T`) in bank; shortest BFS | $O(NL)$ / $O(N)$ |
| 542 | [`📄 LC 542: 01 Matrix`](./07-bfs-level-order/problems/542-01-matrix.md) | [`💻 542-01-matrix.py`](./07-bfs-level-order/problems/542-01-matrix.py) | **Multi-Source** | Seed ALL `0`s at dist `0`; ripple into `1`s | $O(mn)$ / $O(mn)$ |
| 637 | [`📄 LC 637: Average of Levels`](./07-bfs-level-order/problems/637-average-of-levels-in-binary-tree.md) | [`💻 637-average-of-levels-in-binary-tree.py`](./07-bfs-level-order/problems/637-average-of-levels-in-binary-tree.py) | Ring Aggregation | `sum(ring) / len(ring)` per floor | $O(n)$ / $O(n)$ |
| 994 | [`📄 LC 994: Rotting Oranges`](./07-bfs-level-order/problems/994-rotting-oranges.md) | [`💻 994-rotting-oranges.py`](./07-bfs-level-order/problems/994-rotting-oranges.py) | **Multi-Source** | Seed ALL `2`s at $t=0$; verify `fresh == 0` | $O(mn)$ / $O(mn)$ |
| 1765 | [`📄 LC 1765: Map of Highest Peak`](./07-bfs-level-order/problems/1765-map-of-highest-peak.md) | [`💻 1765-map-of-highest-peak.py`](./07-bfs-level-order/problems/1765-map-of-highest-peak.py) | **Multi-Source** | Seed ALL water cells at height `0` | $O(mn)$ / $O(mn)$ |

---

### 14. DFS & Backtracking

> **Folder:** [📂 `08-dfs-backtracking`](./08-dfs-backtracking/README.md) | **Implemented:** 4 Problems
> **Analogy Anchor:** Lazy Manager (delegate subtrees to left/right helpers) & Dressing Room Backtracking (**1. Choose $\to$ 2. Explore $\to$ 3. Undo (`pop`)**).
> **#1 Bug to Never Make:** Always append a **COPY** (`res.append(path[:])`), never the raw `path` list!

#### 📝 Pseudocode & Clean Algorithms to Revise

**Sample 1: Bottom-Up Tree DFS (`104` / `110` / `543. Diameter`)**
```python
def diameter_of_binary_tree(root) -> int:
    best = 0

    def height(node) -> int:
        nonlocal best
        if not node:
            return 0
        left_h = height(node.left)        # Ask left helper
        right_h = height(node.right)      # Ask right helper
        best = max(best, left_h + right_h)
        return 1 + max(left_h, right_h)   # Report height UP to parent!

    height(root)
    return best
```

**Sample 2: Top-Down Tree DFS (`112. Path Sum`)**
```python
def has_path_sum(root, remaining: int) -> bool:
    if not root:
        return False
    if not root.left and not root.right:  # Leaf check!
        return remaining == root.val
    nxt = remaining - root.val
    return has_path_sum(root.left, nxt) or has_path_sum(root.right, nxt)
```

**Sample 3: Backtracking — Subsets / Combinations (`78` / `39`)**
```python
def subsets(nums: list[int]) -> list[list[int]]:
    res, path = [], []

    def backtrack(start: int) -> None:
        res.append(path[:])               # ALWAYS append a copy!
        for i in range(start, len(nums)):
            path.append(nums[i])          # 1. CHOOSE
            backtrack(i + 1)              # 2. EXPLORE (pass 'i' if reuse allowed!)
            path.pop()                    # 3. UNDO (Backtrack!)

    backtrack(0)
    return res
```

**Sample 4: Backtracking — Permutations (`46` — Order Matters!)**
```python
def permute(nums: list[int]) -> list[list[int]]:
    res, path, used = [], [], set()

    def backtrack() -> None:
        if len(path) == len(nums):
            res.append(path[:])
            return
        for x in nums:
            if x in used:
                continue
            used.add(x)                   # 1. CHOOSE
            path.append(x)
            backtrack()                   # 2. EXPLORE
            path.pop()                    # 3. UNDO
            used.remove(x)

    backtrack()
    return res
```

#### 📂 Repo Problem Index (4 Problems)

| # | Problem (.md) | Solution (.py) | Sub-Pattern | Key Invariant | Time / Space |
| :-: | :--- | :--- | :--- | :--- | :-: |
| 104 | [`📄 LC 104: Max Depth of Tree`](./08-dfs-backtracking/problems/104-maximum-depth-of-binary-tree.md) | [`💻 104-maximum-depth-of-binary-tree.py`](./08-dfs-backtracking/problems/104-maximum-depth-of-binary-tree.py) | Bottom-Up DFS | `1 + max(height(L), height(R))` | $O(n)$ / $O(h)$ |
| 110 | [`📄 LC 110: Balanced Binary Tree`](./08-dfs-backtracking/problems/110-balanced-binary-tree.md) | [`💻 110-balanced-binary-tree.py`](./08-dfs-backtracking/problems/110-balanced-binary-tree.py) | Early-Exit DFS | Return `-1` upward the instant `abs(L - R) > 1` | $O(n)$ / $O(h)$ |
| 112 | [`📄 LC 112: Path Sum`](./08-dfs-backtracking/problems/112-path-sum.md) | [`💻 112-path-sum.py`](./08-dfs-backtracking/problems/112-path-sum.py) | Top-Down DFS | Subtract `node.val` down; check `rem == val` at leaf | $O(n)$ / $O(h)$ |
| 543 | [`📄 LC 543: Diameter of Tree`](./08-dfs-backtracking/problems/543-diameter-of-binary-tree.md) | [`💻 543-diameter-of-binary-tree.py`](./08-dfs-backtracking/problems/543-diameter-of-binary-tree.py) | Bottom-Up Global | Bend through node = `L + R`; return `1 + max(L, R)` | $O(n)$ / $O(h)$ |

*(Backtracking Must-Revises: `78. Subsets`, `46. Permutations`, `39. Combination Sum`, `79. Word Search`, `51. N-Queens`)*

---

### 15. Graph Patterns

> **Folder:** [📂 `13-graph-patterns`](./13-graph-patterns/README.md) | **Core Revision Pattern**
> **Analogy Anchor:** 4 named superpowers — **Flood Fill** (sink islands), **Kahn's** (recipe `in_degree == 0`), **Union-Find** (team captains), **Dijkstra's** (toll-road Min-Heap GPS!).

#### 🏆 All 5 Named Graph Algorithms at a Glance
1. **Flood Fill (`200`):** On landing on `'1'`, increment `islands += 1` and sink the entire connected island to `'0'`.
2. **Kahn's Algorithm (`207`, `210`):** Directed dependency ordering (Topological Sort) + cycle detection (`len(order) < n` proves a deadlock cycle!).
3. **Union-Find / DSU (`684`):** Dynamic undirected team merges + instant cycle check (`find(u) == find(v)`). Path Compression + Union by Rank makes every call practically $O(1)$!
4. **Dijkstra's Algorithm (`743`):** Shortest path with **non-negative weights ($\ge 0$)** using a Min-Heap `(dist, node)`. First time a node pops, its shortest distance is **permanently locked**!
5. **Bellman-Ford (`787`) & MST — Kruskal's/Prim's (`1584`):** Negative weights or "at most $K$ stops" $\implies$ Bellman-Ford (relax all edges $K+1$ or $V-1$ times). Cheapest cable connecting ALL cities $\implies$ Kruskal's (sort edges + Union-Find) or Prim's (Min-Heap).

#### 📝 Pseudocode & Clean Algorithms to Revise

**Sample 1: Flood Fill — Sinking Islands (`200. Number of Islands`)**
```python
def num_islands(grid: list[list[str]]) -> int:
    rows, cols = len(grid), len(grid[0])
    islands = 0

    def sink(r: int, c: int) -> None:
        if r < 0 or r >= rows or c < 0 or c >= cols or grid[r][c] != "1":
            return
        grid[r][c] = "0"                  # Sink land -> water!
        sink(r + 1, c); sink(r - 1, c); sink(r, c + 1); sink(r, c - 1)

    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == "1":
                islands += 1
                sink(r, c)
    return islands
```

**Sample 2: Named Algorithm — Kahn's Topological Sort (`207` / `210`)**
```python
from collections import deque

def topo_sort_kahn(n: int, prerequisites: list[list[int]]) -> list[int]:
    adj = [[] for _ in range(n)]
    in_degree = [0] * n

    for course, prereq in prerequisites:
        adj[prereq].append(course)
        in_degree[course] += 1

    ready = deque([i for i in range(n) if in_degree[i] == 0])
    order = []

    while ready:
        curr = ready.popleft()
        order.append(curr)
        for nxt in adj[curr]:
            in_degree[nxt] -= 1
            if in_degree[nxt] == 0:
                ready.append(nxt)

    return order if len(order) == n else []   # Empty list => cycle deadlock!
```

**Sample 3: Named Algorithm — Union-Find / DSU (`684. Redundant Connection`)**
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
        bx, by = self.find(x), self.find(y)
        if bx == by:
            return False                                # Already connected => CYCLE!
        if self.rank[bx] < self.rank[by]:
            bx, by = by, bx
        self.parent[by] = bx
        if self.rank[bx] == self.rank[by]:
            self.rank[bx] += 1
        return True
```

**Sample 4: Named Algorithm — Dijkstra's Shortest Path (`743. Network Delay Time`)**
```python
import heapq

def dijkstra(adj: dict[int, list[tuple[int, int]]], start: int) -> dict[int, int]:
    heap = [(0, start)]                   # (distance_so_far, node)
    dist = {}

    while heap:
        d, u = heapq.heappop(heap)
        if u in dist:
            continue                      # Skip stale entry; u is already locked!
        dist[u] = d

        for v, weight in adj[u]:
            if v not in dist:
                heapq.heappush(heap, (d + weight, v))

    return dist
```

#### 📂 Must-Revise Problems
`200. Number of Islands` | `133. Clone Graph` | `207 & 210. Course Schedule I & II` (**Kahn's**) | `684. Redundant Connection` (**Union-Find**) | `743. Network Delay Time` (**Dijkstra's**) | `1584. Min Cost to Connect All Points` (**MST**) | `787. Cheapest Flights Within K Stops` (**Bellman-Ford**)

---

### 16. Dynamic Programming

> **Folder:** [📂 `09-dynamic-programming`](./09-dynamic-programming/README.md) | **Implemented:** 1 Problem *(+ Core DP Families)*
> **Analogy Anchor:** Lazy Genius's Sticky-Note Wall — never solve the same subproblem twice!

#### 🏆 The 4-Step Recipe to Crack ANY DP Problem (Fill Before Coding!)
1. **Plain-English Meaning of `dp[i]`** *(e.g., "fewest coins to make amount `i`")*.
2. **Base Case** *(what you know for free, e.g., `dp[0] = 0`)*.
3. **Transition** *(which earlier sticky notes feed into `i`?)*.
4. **Final Answer Location** *(is it `dp[n]`, or `max(dp)` like Kadane's/LIS?)*.

#### 📝 Pseudocode & Clean Algorithms to Revise

**Sample 1: 1D Linear DP — Skip vs. Take (`198. House Robber` — $O(1)$ Space)**
```python
def rob(nums: list[int]) -> int:
    two_back = 0
    one_back = 0

    for cash in nums:
        best_here = max(one_back, cash + two_back)  # Skip vs. Rob!
        two_back, one_back = one_back, best_here

    return one_back
```

**Sample 2: Unbounded Knapsack — Beating Alien Coins (`322. Coin Change`)**
```python
def coin_change(coins: list[int], amount: int) -> int:
    dp = [amount + 1] * (amount + 1)      # Fill with "impossible"
    dp[0] = 0                             # Base case: 0 coins for 0 cents

    for amt in range(1, amount + 1):
        for coin in coins:
            if coin <= amt:
                dp[amt] = min(dp[amt], dp[amt - coin] + 1)

    return dp[amount] if dp[amount] <= amount else -1
```

**Sample 3: 1D Subsequence DP (`300. Longest Increasing Subsequence`)**
```python
def length_of_lis(nums: list[int]) -> int:
    dp = [1] * len(nums)                  # Every number alone is a streak of 1

    for i in range(len(nums)):
        for j in range(i):
            if nums[j] < nums[i]:
                dp[i] = max(dp[i], dp[j] + 1)

    return max(dp)                        # Final answer can end ANYWHERE!
```

**Sample 4: 2D Checkerboard Grid — Two Strings (`1143. Longest Common Subsequence`)**
```python
def longest_common_subsequence(s1: str, s2: str) -> int:
    m, n = len(s1), len(s2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]

    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if s1[i - 1] == s2[j - 1]:
                dp[i][j] = 1 + dp[i - 1][j - 1]     # Match -> diagonal + 1
            else:
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])  # Skip 1 char

    return dp[m][n]
```

#### 📂 Repo Problem Index (1 Problem + Core DP Families)

| # | Problem (.md) | Solution (.py) | Sub-Pattern | Key Invariant | Time / Space |
| :-: | :--- | :--- | :--- | :--- | :-: |
| 53 | [`📄 LC 53: Maximum Subarray`](./09-dynamic-programming/problems/53-maximum-subarray.md) | [`💻 53-maximum-subarray.py`](./09-dynamic-programming/problems/53-maximum-subarray.py) | **Kadane's 1D DP** | Drop negative backpack: `curr = max(x, curr + x)` | $O(n)$ / $O(1)$ |

*(Core DP Must-Revises: `70. Climbing Stairs`, `198. House Robber`, `322. Coin Change`, `300. LIS`, `139. Word Break`, `62. Unique Paths`, `416. Partition Equal Subset Sum`, `1143. LCS`, `72. Edit Distance`)*

---

## ⚡ 4. Interactive 20-Question Active-Recall Quiz

Test your pattern-recognition reflexes **before clicking**!

<details>
  <summary><b>1. Unsorted array returning original indices vs. returning unique triplets summing to 0?</b></summary>
  <p><b>Answer:</b> Original indices (<code>1. Two Sum</code>) → <b>HashMap</b> (sorting scrambles indices!). Unique triplets (<code>15. 3Sum</code>) → <b>Sort + Pin 1 + Two Pointers + Skip Twin Brothers</b>!</p>
</details>

<details>
  <summary><b>2. In Dutch National Flag (<code>75. Sort Colors</code>), why do we NOT increment <code>mid</code> after swapping with <code>high</code>?</b></summary>
  <p><b>Answer:</b> Because the element swapped in from <code>high</code> is brand new and uninspected — <code>mid</code> must evaluate it on the next loop tick!</p>
</details>

<details>
  <summary><b>3. What is the key difference between <code>11. Container With Most Water</code> and <code>42. Trapping Rain Water</code>?</b></summary>
  <p><b>Answer:</b> Container = 1 tank between 2 walls → always move the <b>shorter wall</b>. Rain Water = puddles over every bar → <code>min(left_max, right_max) - height</code>, always process whichever max wall is <b>smaller</b>!</p>
</details>

<details>
  <summary><b>4. When does Sliding Window BREAK on subarray sums, and what replaces it?</b></summary>
  <p><b>Answer:</b> When the array contains <b>negative numbers</b>! Dropping a negative from the left increases the sum. Switch to <b>Prefix Sum + HashMap</b> (seeded with <code>{0: 1}</code>) or <b>Kadane's</b> (for max sum).</p>
</details>

<details>
  <summary><b>5. In a variable Sliding Window, where do you record <code>best</code> for LONGEST vs. SHORTEST?</b></summary>
  <p><b>Answer:</b> <b>Longest</b> → record <b>AFTER</b> the <code>while</code> shrink loop (once valid again). <b>Shortest</b> → record <b>INSIDE</b> the <code>while</code> shrink loop (while still valid!).</p>
</details>

<details>
  <summary><b>6. How do <code>121. Stock I</code> and <code>122. Stock II</code> differ?</b></summary>
  <p><b>Answer:</b> <b>Stock I</b> (1 trade, Sliding Window): teleport <code>buy = sell</code> on any cheaper day. <b>Stock II</b> (unlimited trades, Greedy): pocket <code>prices[i] - prices[i-1]</code> on EVERY uphill day!</p>
</details>

<details>
  <summary><b>7. Why does Floyd's Phase 2 (reset <code>slow = head</code>, walk 1x + 1x) always meet at the cycle entrance?</b></summary>
  <p><b>Answer:</b> Because $2(A + B) = A + 2B + C \implies A = C$! Runway distance ($A$) equals remaining loop distance ($C$) back to the gate.</p>
</details>

<details>
  <summary><b>8. How do you spot a disguised "Binary Search on Answer Space" problem (like Koko Bananas or Sqrt)?</b></summary>
  <p><b>Answer:</b> It asks for the <b>minimum/maximum feasible speed, capacity, or days</b> where answers form a clean lightbulb split: <code>[False, False, True, True]</code>!</p>
</details>

<details>
  <summary><b>9. Intervals Sorting Rule: START time vs. END time vs. Sweep Line?</b></summary>
  <p><b>Answer:</b> <b>Merge/Insert</b> → Sort by START. <b>Activity Selection</b> (max non-overlapping / min removals / balloons) → Sort by <b>END</b>! <b>Peak simultaneous rooms</b> → Sweep Line (<code>+1</code> start, <code>-1</code> end, ties put <code>-1</code> first!).</p>
</details>

<details>
  <summary><b>10. How do you quickly test if Greedy will FAIL?</b></summary>
  <p><b>Answer:</b> Try inventing an <b>Alien Coins (<code>[1, 3, 4]</code> for <code>6</code>)</b> counter-example! If taking the local best traps your future self, switch to <b>DP</b>.</p>
</details>

<details>
  <summary><b>11. Monotonic Stack: Decreasing vs. Increasing, and WHY store indices instead of values?</b></summary>
  <p><b>Answer:</b> <b>Decreasing</b> finds Next GREATER; <b>Increasing</b> finds Next SMALLER (Histogram). Always store <b>indices</b> so you can compute widths/distances (<code>i - popped</code>) AND still read values via <code>arr[idx]</code>!</p>
</details>

<details>
  <summary><b>12. Why use a MIN-Heap (not a Max-Heap!) to find the K LARGEST elements?</b></summary>
  <p><b>Answer:</b> Tiny VIP Table of size <code>K</code>! Whenever seat <code>K+1</code> arrives, the bouncer kicks out the <b>smallest</b> person at the top — leaving the <code>K</code> largest survivors, with the exact K-th largest sitting at <code>heap[0]</code>!</p>
</details>

<details>
  <summary><b>13. How does the Two-Heaps Seesaw find a streaming Median in O(1)?</b></summary>
  <p><b>Answer:</b> Left = <b>Max-Heap</b> (smaller half), Right = <b>Min-Heap</b> (larger half), kept balanced within 1 item. Median lives right at the two peaks!</p>
</details>

<details>
  <summary><b>14. Why does every Trie node need an <code>is_end</code> (⭐ Gold Star) flag?</b></summary>
  <p><b>Answer:</b> Without it, inserting <code>"apple"</code> would falsely make <code>search("app")</code> return <code>True</code> just because prefix rooms <code>a → p → p</code> exist!</p>
</details>

<details>
  <summary><b>15. What does <code>n &amp; (n - 1)</code> do, and which 2 problems does it solve in 1 line?</b></summary>
  <p><b>Answer:</b> <b>Brian Kernighan's trick</b> zaps the <b>rightmost <code>1</code>-bit</b>! Solves <code>191. Number of 1 Bits</code> (count zaps) and <code>231. Power of Two</code> (<code>n &gt; 0 and n &amp; (n - 1) == 0</code>).</p>
</details>

<details>
  <summary><b>16. What are the 2 deadliest bugs in Grid BFS?</b></summary>
  <p><b>Answer:</b> (1) Marking <code>visited</code> on <i>pop</i> instead of <b>on push</b> (causes exponential duplicate pushes &amp; TLE!). (2) Forgetting to enqueue <b>ALL sources at $t=0$</b> in Multi-Source BFS!</p>
</details>

<details>
  <summary><b>17. What is the #1 Python bug in Backtracking (Subsets / Permutations)?</b></summary>
  <p><b>Answer:</b> Writing <code>res.append(path)</code> instead of <code>res.append(path[:])</code>! Without copying, every entry in <code>res</code> becomes empty <code>[]</code> once backtracking finishes popping!</p>
</details>

<details>
  <summary><b>18. How does Kahn's Algorithm detect a cycle in a directed graph (Course Schedule)?</b></summary>
  <p><b>Answer:</b> Nodes inside a cycle never drop to <code>in_degree == 0</code>, so they never enter the Ready Queue! If <code>len(order) &lt; num_courses</code>, a cycle exists!</p>
</details>

<details>
  <summary><b>19. BFS vs. Dijkstra's vs. Bellman-Ford — when do you pick each for Shortest Path?</b></summary>
  <p><b>Answer:</b> Unweighted (all edges = 1) → <b>BFS</b>. Non-negative weights ($\ge 0$) → <b>Dijkstra's (Min-Heap)</b>. Negative weights or "at most K stops" → <b>Bellman-Ford</b>!</p>
</details>

<details>
  <summary><b>20. What are the 4 blanks you MUST fill before coding ANY DP problem?</b></summary>
  <p><b>Answer:</b> (1) Plain-English meaning of <code>dp[i]</code>, (2) Base case, (3) Transition choices feeding into <code>i</code>, (4) Where the final answer lives (<code>dp[n]</code> vs <code>max(dp)</code>).</p>
</details>

---

## ⏱️ 5. Big-O Master Cheat Sheet (Plain English!)

| Pattern | Typical Time | Typical Space | Plain-English Reason |
| :--- | :---: | :---: | :--- |
| **HashMap / Frequency Map** | $O(N)$ | $O(N)$ | Empty crate once ($N$), buy up to $N$ weighing scales |
| **Prefix Sum** | $O(N)$ build / $O(1)$ query | $O(N)$ *(or $O(1)$ in-place)* | Write nightly piggy-bank totals once; 1 subtraction per query |
| **Two Pointers** | $O(N)$ *(3Sum $O(N^2)$, 4Sum $O(N^3)$)* | $O(1)$ | Hands move inward and never walk backward — zero extra crates |
| **Sliding Window** | $O(N)$ | $O(1)$ or $O(K)$ | Caterpillar head (`R`) & tail (`L`) each touch every spot at most once ($\le 2N$) |
| **Fast & Slow (Floyd's)** | $O(N)$ | $O(1)$ | Hare closes gap by 1 per turn; only 2 runner variables |
| **Binary Search** | $O(\log N)$ | $O(1)$ | Chopping 1,000,000 in half takes only 20 chops! |
| **Intervals** | $O(N \log N)$ | $O(N)$ | Sorting the messy sticky notes dominates the cost |
| **Greedy / Kadane's** | $O(N)$ *(or $O(N \log N)$ if sorted)* | $O(1)$ | Single forward pass, tracking 1–2 running variables |
| **Monotonic Stack / Deque** | $O(N)$ | $O(N)$ *(Deque: $O(K)$)* | Every item sits on the bench once & pops at most once ($\le 2N$) |
| **Heap (Top-K / Push-Pop)** | $O(N \log K)$ / $O(\log N)$ | $O(K)$ / $O(N)$ | Bubble through pyramid of height $\log K$; Floyd's `heapify` is $O(N)$! |
| **Trie** | $O(L)$ per word | $O(\text{Total Chars})$ | Only walks $L$ letter doors, regardless of dictionary size |
| **Bit Manipulation** | $O(1)$ or $O(N)$ | $O(1)$ | Flips switches in-place (Kernighan loops only for set `1`-bits!) |
| **BFS / Tree DFS** | $O(V + E)$ *(Tree: $O(N)$)* | $O(V)$ *(DFS stack: $O(H)$)* | Touches every room and hallway once |
| **Backtracking** | $O(N \cdot 2^N)$ or $O(N \cdot N!)$ | $O(N)$ call stack | Explores every branch of the dressing-room decision tree |
| **Graphs (Kahn's / DSU / Dijkstra)** | $O(V+E)$ / $O(E\,\alpha(V))$ / $O((V+E)\log V)$ | $O(V + E)$ | Kahn's linear; DSU near-$O(1)$ per union; Dijkstra uses Min-Heap |
| **Dynamic Programming** | $(\text{\# Sticky Notes}) \times (\text{Work per Note})$ | $O(N)$ or $O(M \cdot N)$ | 1D = $O(N)$ (often $O(1)$ space!); Coin Change = $O(A \cdot C)$; 2D = $O(M \cdot N)$ |