# 08. DFS (Depth-First Search) & Backtracking

> **Think of it like this:** BFS sends out wide ripples; **DFS is a fearless cave explorer** who picks ONE tunnel, marches ALL the way to the very dead end, writes down what they discovered, and **walks backward to try the next tunnel**!

---

## 1. Story 1: The Cave Explorer & The "Delegate to Your Helpers!" Trick (Tree DFS)

Imagine you are standing at the top of a giant tree (`root`), and someone asks:
**"How tall is this tree?" (`104. Maximum Depth`)**

Don't panic and try to trace 100 branches in your head! Use the **Lazy Manager Rule (Recursion)**:
1. **Dead End (`if not node: return 0`):** If there's no tree here, height is `0`!
2. **Ask Your Two Helpers:**
   * *"Hey Left Helper! Go measure the ENTIRE left side and tell me one number (`left_h`)."*
   * *"Hey Right Helper! Go measure the ENTIRE right side and tell me one number (`right_h`)."*
3. **Combine at Your Desk:** My height is simply **`1 + max(left_h, right_h)`**!

```mermaid
flowchart TD
    Root["👑 Manager (Node 3)<br/>1 + max(1, 2) = <b>3!</b>"]
    Root -->|"Ask Left:<br/>Returns <b>1</b>"| L["Helper (Node 9)<br/>1 + max(0, 0) = 1"]
    Root -->|"Ask Right:<br/>Returns <b>2</b>"| R["Helper (Node 20)<br/>1 + max(1, 1) = 2"]
    R --> RL["Node 15 (1)"]
    R --> RR["Node 7 (1)"]
```

### The 2 Magic Flavors of Tree DFS (Right Inside Your Repo!)
1. **Top-Down (Pass Info DOWN the Tunnel):** Carry a running clue *down* to your helpers!
   * **`112. Path Sum`:** Subtract `node.val` from `target` as you walk down; when you hit a **leaf** (no kids!), check if `remaining == node.val`!
2. **Bottom-Up (Report Info UP to the Boss):** Helpers compute a number below and hand it *up*!
   * **`104. Max Depth`:** Report `1 + max(left, right)` upward.
   * **`543. Diameter of Binary Tree`:** At every node, the longest bend passing THROUGH you is **`left_h + right_h`**! Update a global `best`, while still reporting your height `1 + max(left_h, right_h)` up to your parent!
   * **`110. Balanced Binary Tree`:** If `abs(left_h - right_h) > 1`, scream **`-1` (BROKEN!)** all the way up to the boss!

---

## 2. Story 2: Trying On Outfits in a Dressing Room (Backtracking!)

**Backtracking** is just **DFS with an "Undo" Button**!

Imagine you want to list **EVERY possible subset (outfit combo)** you can make from **`[ 1, 2 ]`** (`78. Subsets`):
You stand in a dressing room with an empty basket `path = []`, and for EVERY item you follow the exact **3-Step Dance**:
1. **CHOOSE:** Put item `x` into your basket (`path.append(x)`).
2. **EXPLORE:** Walk forward to decide the remaining items (`dfs(...)`).
3. **UN-CHOOSE (BACKTRACK!):** Take item `x` **BACK OUT** (`path.pop()`) so your basket is clean to try the NEXT choice!

```mermaid
flowchart TD
    Start["🧺 Basket: [ ]<br/>Decide on <b>1</b>"]
    Start -->|"✅ Take 1"| T1["🧺 [ 1 ]<br/>Decide on <b>2</b>"]
    Start -->|"❌ Skip 1"| S1["🧺 [ ]<br/>Decide on <b>2</b>"]
    T1 -->|"✅ Take 2"| R1["🎉 <b>[ 1, 2 ]</b>"]
    T1 -->|"❌ Skip 2"| R2["🎉 <b>[ 1 ]</b>"]
    S1 -->|"✅ Take 2"| R3["🎉 <b>[ 2 ]</b>"]
    S1 -->|"❌ Skip 2"| R4["🎉 <b>[ ]</b>"]
```

<details>
  <summary><b>👆 Click here to see the Backtracking Cheat Sheet: Subsets vs. Permutations vs. Combinations!</b></summary>
  <br/>
  <table>
    <thead>
      <tr>
        <th>Problem Family</th>
        <th>What Changes in the 3-Step Dance?</th>
        <th>Example for <code>[1, 2, 3]</code></th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b>Subsets (<code>78</code>)</b></td>
        <td>Save <code>path[:]</code> at EVERY node; loop from <code>start</code> forward so <code>[1, 2]</code> isn't repeated as <code>[2, 1]</code>.</td>
        <td><code>[], [1], [2], [1,2], ...</code></td>
      </tr>
      <tr>
        <td><b>Combinations / Combination Sum (<code>39</code>)</b></td>
        <td>Save only when <code>target == 0</code>! Pass <code>i</code> (not <code>i + 1</code>) if you're allowed to reuse the same number!</td>
        <td><code>[2, 2, 3]</code> sums to <code>7</code></td>
      </tr>
      <tr>
        <td><b>Permutations (<code>46</code>)</b></td>
        <td>Order matters (<code>[1,2]</code> ≠ <code>[2,1]</code>)! Always loop from <code>0</code> and skip numbers in a <code>used</code> set!</td>
        <td><code>[1,2,3], [1,3,2], [2,1,3]...</code></td>
      </tr>
    </tbody>
  </table>
  <p><b>⚠️ Top Beginner Bug:</b> Always append a <b>COPY</b> (<code>result.append(path[:])</code> or <code>path.copy()</code>)! If you write <code>result.append(path)</code>, every answer will turn into empty <code>[]</code> after backtracking finishes!</p>
</details>

---

## 3. WAIT! When Do You Use DFS/Backtracking vs. BFS or DP? (Constraint Lock-In)

```mermaid
flowchart TD
    Q1{"What is the problem asking for?"}
    Q1 -->|"Tree height / diameter / root-to-leaf path"| YesDFS["✅ USE TREE DFS (Recursion)!"]
    Q1 -->|"LIST ALL valid subsets / permutations /<br/>Sudoku / N-Queens / Word Search"| YesBT["✅ USE BACKTRACKING (Choose → Explore → Undo)!<br/>(Watch for tiny constraints like N <= 15 or N <= 20!)"]
    Q1 -->|"Only COUNT how many ways, or find MIN/MAX cost<br/>(and N is big, like N = 1000!)"| UseDP["🛑 Backtracking will Time Limit Exceed (TLE)!<br/>Use <b>Dynamic Programming (DP)</b> instead!"]
    Q1 -->|"Shortest steps in an unweighted maze/graph"| UseBFS["🛑 DFS might wander down a 1,000-step tunnel first!<br/>Use <b>BFS</b> for shortest unweighted paths!"]
```

---

## 4. Simple Python Code (Just Like the Stories)

### Pattern A: Bottom-Up Tree DFS (`543. Diameter of Binary Tree`)
```python
def diameter_of_binary_tree(root) -> int:
    best_diameter = 0

    def height(node) -> int:
        nonlocal best_diameter
        if not node:
            return 0

        left_h = height(node.left)      # Ask Left Helper
        right_h = height(node.right)    # Ask Right Helper

        # Longest path bending THROUGH this node:
        best_diameter = max(best_diameter, left_h + right_h)

        # Report my own height UP to my boss:
        return 1 + max(left_h, right_h)

    height(root)
    return best_diameter
```

### Pattern B: Top-Down Tree DFS (`112. Path Sum`)
```python
def has_path_sum(root, remaining: int) -> bool:
    if not root:
        return False

    # Hit a leaf (dead end with no children) -> check exact match!
    if not root.left and not root.right:
        return remaining == root.val

    new_remaining = remaining - root.val
    return (has_path_sum(root.left, new_remaining) or
            has_path_sum(root.right, new_remaining))
```

### Pattern C: Dressing Room Backtracking (`78. Subsets`)
```python
def subsets(nums: list[int]) -> list[list[int]]:
    results = []
    basket = []

    def explore(start: int) -> None:
        results.append(basket[:])       # Save a COPY of current outfit!

        for i in range(start, len(nums)):
            basket.append(nums[i])      # 1. CHOOSE
            explore(i + 1)              # 2. EXPLORE
            basket.pop()                # 3. UN-CHOOSE (Backtrack!)

    explore(0)
    return results
```

---

## 5. Your Practice Ladder (Easy → Hard)

### Stage 1: Tree DFS (In Your Repo!)
1. [104. Maximum Depth of Binary Tree](./problems/104-maximum-depth-of-binary-tree.md) — *Purest Lazy Manager recursion*
2. [112. Path Sum](./problems/112-path-sum.md) — *Top-Down: pass remaining sum down to leaves*
3. [543. Diameter of Binary Tree](./problems/543-diameter-of-binary-tree.md) — *Bottom-Up: update global `left_h + right_h` while returning height*
4. [110. Balanced Binary Tree](./problems/110-balanced-binary-tree.md) — *Bottom-Up: scream `-1` upward if unbalanced!*

### Stage 2: Classic Backtracking (Add Next!)
5. **78. Subsets** (Medium) — *Take or Skip dressing room*
6. **46. Permutations** (Medium) — *All orderings with a `used` set*
7. **39. Combination Sum** (Medium) — *Reuse items while subtracting from target*
8. **79. Word Search** (Medium) — *Grid DFS: mark visited `#`, explore 4 ways, restore letter!*
9. **51. N-Queens** (Hard) — *Place queens row by row, backtrack when attacked!*

---

## 6. Time & Space Explained Simply

<table>
  <thead>
    <tr>
      <th>Type</th>
      <th>What It Means in Our Story</th>
      <th>Big-O Time</th>
      <th>Big-O Space</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>Tree DFS (<code>104</code>, <code>110</code>, <code>112</code>, <code>543</code>)</b></td>
      <td>Cave explorer touches every node once; call stack goes as deep as the tree's height <code>H</code>.</td>
      <td><code>O(N)</code></td>
      <td><code>O(H)</code></td>
    </tr>
    <tr>
      <td><b>Subsets Backtracking</b></td>
      <td>Every one of <code>N</code> items has 2 choices (Take or Skip) → $2^N$ total outfits!</td>
      <td><code>O(N * 2^N)</code></td>
      <td><code>O(N)</code> stack</td>
    </tr>
    <tr>
      <td><b>Permutations Backtracking</b></td>
      <td><code>N</code> choices for spot 1, <code>N-1</code> for spot 2... → $N!$ total orderings!</td>
      <td><code>O(N * N!)</code></td>
      <td><code>O(N)</code> stack</td>
    </tr>
  </tbody>
</table>