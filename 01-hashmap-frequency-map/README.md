# 01. HashMap & Frequency Map

> **Think of it like this:** Instead of digging through one giant messy box over and over, sort your stuff into **labeled crates** so you can grab what you need on the **very first try**.

---

## 1. The Story: The Mystery Fruit Crate

Imagine you have **one giant closed crate** filled with 99 oranges and **1 single lime**. You cannot see inside.

Someone tells you: **"Quick, get me a lime!"**
* In the worst case, you pull out **all 99 oranges** before finally touching that 1 lime!

### Now, what is the smarter way?
Use **two labeled crates** instead of one mixed crate:
* Crate 1 has a sticker: **`ORANGES`**
* Crate 2 has a sticker: **`LIMES`**

Now when someone says **"Get me a lime!"**, you walk straight to the **`LIMES`** crate and grab one instantly!

```mermaid
flowchart LR
    subgraph Bad["❌ One Giant Messy Crate (Slow!)"]
        direction LR
        M["📦 Mystery Box<br/>🍊🍊🍊🍊...🍋"] -->|"Check 1 by 1"| Slow["Might empty the<br/>WHOLE box!"]
    end

    subgraph Good["✅ Labeled Crates = HashMap (Instant!)"]
        direction LR
        Ask["'Give me a 🍋!'"] -->|"Look at the label"| Crate2["📦 Label: 🍋 LIMES<br/>Grab immediately!"]
    end
```

**That labeled-crate system is a HashMap!** *(In Python, it is called a **dictionary**, written `{}`.)*

---

## 2. How Counting Works: The Weighing Scales Analogy

Suppose you have a mixed crate of **apples, oranges, limes, and mangoes**, and your boss asks:
**"How many of each fruit do we have?"**

1. Set up empty **weighing scales** on a table — each with a fruit label.
2. Pull fruits out of the messy crate **one by one**, dropping each onto its matching scale.
3. Once the crate is empty, you can read ANY fruit's count in one instant glance!

```mermaid
flowchart TD
    Crate["📦 Messy Fruit Crate<br/>🍎 🍊 🍎 🍋 🥭 🍎 🍊"] -->|"Pick 1 fruit at a time<br/>(Empty crate ONCE!)"| Sort{"What fruit<br/>is in my hand?"}
    Sort -->|"🍎"| S1["⚖️ Apple Scale<br/><b>Count: 3</b>"]
    Sort -->|"🍊"| S2["⚖️ Orange Scale<br/><b>Count: 2</b>"]
    Sort -->|"🍋"| S3["⚖️ Lime Scale<br/><b>Count: 1</b>"]
    Sort -->|"🥭"| S4["⚖️ Mango Scale<br/><b>Count: 1</b>"]
```

---

## 3. Let's Solve 3 Real Problems Together (Interactive!)

### Problem 1 (Easy): Find the Most Frequent Number
**Question:** Given `[4, 2, 4, 9, 4, 2]`, which number appears the most times?
Drop every number onto its labeled scale → Scale `4` hits `3` (heaviest!).

---

### Problem 2 (Classic): Two Sum — The "Missing Puzzle Piece" Trick (`1. Two Sum`)
**Question:** Given `[2, 7, 11, 15]` and target **`9`**, find the original indices of two numbers that add up to `9`.

Every time you pick up a piece from the crate, ask ONE question:
> **"What missing piece do I need? (`missing = 9 - current`) Have I already put that missing piece on my labeled table?"**

<details>
  <summary><b>👆 Click here to step through [2, 7, 11, 15] for Target = 9</b></summary>
  <br/>
  <table>
    <thead>
      <tr>
        <th>Step</th>
        <th>Piece in Hand</th>
        <th>Missing Piece Needed (<code>9 - piece</code>)</th>
        <th>On My Table Already?</th>
        <th>Action</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b>1</b></td>
        <td><code>2</code> (spot 0)</td>
        <td><code>9 - 2 = 7</code></td>
        <td>❌ No (Table empty)</td>
        <td>Store <code>2 → spot 0</code> on table</td>
      </tr>
      <tr>
        <td><b>2</b></td>
        <td><code>7</code> (spot 1)</td>
        <td><code>9 - 7 = 2</code></td>
        <td>✅ <b>YES!</b> <code>2</code> is at spot 0!</td>
        <td>🎉 Match found! Return <code>[0, 1]</code>!</td>
      </tr>
    </tbody>
  </table>
</details>

### Bake It In: The Complete `2Sum → 3Sum → 4Sum` Decision Map!
Never mix up when to use **HashMap** vs **Two Pointers** on the Sum family:

<table>
  <thead>
    <tr>
      <th>Problem</th>
      <th>Input</th>
      <th>Best Tool</th>
      <th>Why?</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>1. Two Sum</b></td>
      <td>Unsorted, need <b>original indices</b></td>
      <td><b>HashMap</b> (Missing Piece!)</td>
      <td>Sorting would destroy the original indices!</td>
    </tr>
    <tr>
      <td><b>167. Two Sum II</b></td>
      <td><b>Already Sorted!</b></td>
      <td><b>Two Pointers</b> (Toy Shelf)</td>
      <td>Zero extra memory (<code>O(1)</code> space)!</td>
    </tr>
    <tr>
      <td><b>15. 3Sum</b> / <b>16. 3Sum Closest</b></td>
      <td>Unsorted, return <b>values</b></td>
      <td><b>Sort + Pin 1 + Two Pointers</b></td>
      <td>Sorting makes skipping duplicate triplets effortless!</td>
    </tr>
    <tr>
      <td><b>18. 4Sum</b></td>
      <td>Unsorted, return <b>values</b></td>
      <td><b>Sort + Pin 2 + Two Pointers</b></td>
      <td>Same exact trick with 2 pinned fingers!</td>
    </tr>
  </tbody>
</table>

---

### Problem 3 (Medium): Group Anagrams (`49`) — Matching Laundry Crates
Sort each word's letters alphabetically to make the sticker on its crate (`"eat"`, `"tea"`, `"ate"` → all go into crate **`"aet"`**!).

```mermaid
flowchart LR
    W1["'eat' → 'aet'"] --> B1["📦 Crate 'aet'<br/>['eat', 'tea', 'ate']"]
    W2["'tea' → 'aet'"] --> B1
    W3["'ate' → 'aet'"] --> B1
    W4["'tan' → 'ant'"] --> B2["📦 Crate 'ant'<br/>['tan', 'nat']"]
    W5["'nat' → 'ant'"] --> B2
    W6["'bat' → 'abt'"] --> B3["📦 Crate 'abt'<br/>['bat']"]
```

---

## 4. BONUS NAMED ALGORITHM: Boyer-Moore Voting (`169. Majority Element`)

> **What if someone says:** *"Find the number that appears MORE than half the time (over 50%) — and you are **NOT ALLOWED** to buy HashMap weighing scales (`O(1)` space)!"*

### The Analogy: The Arena Battle!
Imagine an arena with teams of knights. One team (say Team `7`) has **more than HALF** of all knights in the entire arena!
Rule: Whenever two knights from **different teams** meet, they knock **each other** out (1-for-1 cancel!).
Because Team `7` has MORE than 50% of all knights, even if EVERY other team gangs up on them, **Team `7` is GUARANTEED to be the last knight standing!**

* Keep 1 `champion` and 1 `votes` counter (starting at `0`).
* If `votes == 0`, the new knight takes the throne (`champion = num`).
* If `num == champion`, friend arrived (`votes += 1`); else enemy arrived (`votes -= 1`)!

---

## 5. WAIT! When Do You NOT Need a HashMap? (The Conveyor Belt Rule)

If a factory **conveyor belt** guarantees items arrive **SORTED** (`🍎 🍎 🍎 ➡️ 🍊 🍊 ➡️ 🍋 🍋 🍋`), you don't need 3 scales! Once the first `🍊` appears, you know apples are finished forever—so you can reuse **ONE single scale** (`O(1)` space)!

```mermaid
flowchart TD
    Start{"What does the input look like?"}
    Start -->|"Messy / Unsorted<br/>(Random order)"| NeedHM["✅ USE A HASHMAP!<br/>(Labeled crates give instant lookup)"]
    Start -->|"Already Sorted<br/>(Ascending / Descending)"| NoHM["🛑 Probably DON'T need a HashMap!<br/>Use a single counter, Two Pointers,<br/>or Binary Search to save space!"]
```

---

## 6. Simple Python Code (Just Like the Stories)

### Pattern A: Weighing Scales (Count Frequencies)
```python
def most_frequent(nums: list[int]) -> int:
    scales = {}
    for num in nums:
        scales[num] = scales.get(num, 0) + 1
    return max(scales, key=scales.get)
```

### Pattern B: Missing Puzzle Piece (`1. Two Sum`)
```python
def two_sum(nums: list[int], target: int) -> list[int]:
    table = {}
    for i, num in enumerate(nums):
        missing = target - num
        if missing in table:
            return [table[missing], i]
        table[num] = i
    return []
```

### Pattern C: Boyer-Moore Voting Algorithm (`O(1)` Majority Element)
```python
def majority_element(nums: list[int]) -> int:
    champion = None
    votes = 0

    for num in nums:
        if votes == 0:
            champion = num
        votes += 1 if num == champion else -1

    return champion
```

---

## 7. Your Practice Ladder (Easy → Hard)

1. [217. Contains Duplicate](./problems/217-contains-duplicate.md) — *Stop if an item already has a twin in the crate*
2. [242. Valid Anagram](./problems/242-valid-anagram.md) — *Compare weighing scales of both words*
3. [1. Two Sum](./problems/1-two-sum.md) — *The Missing Puzzle Piece trick*
4. [136. Single Number](./problems/136-single-number.md) — *HashMap scales vs. zero-space XOR trick*
5. [49. Group Anagrams](./problems/49-group-anagrams.md) — *Sorted-letter laundry crates*
6. [347. Top K Frequent Elements](./problems/347-top-k-frequent-elements.md) — *Find the top K heaviest scales*
7. [128. Longest Consecutive Sequence](./problems/128-longest-consecutive-sequence.md) — *Check `num + 1` instantly in a Set*
8. [560. Subarray Sum Equals K](./problems/560-subarray-sum-equals-k.md) — *Missing piece trick + Piggy Bank Prefix Sum*

---

## 8. Time & Space Explained Simply (The Big Trade-Off!)

<table>
  <thead>
    <tr>
      <th>Concept</th>
      <th>What It Means in Our Fruit Story</th>
      <th>Big-O Name</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>Reaching into a labeled crate</b></td>
      <td>Walk straight to the <code>LIMES</code> crate — 1 instant grab!</td>
      <td><b><code>O(1)</code></b></td>
    </tr>
    <tr>
      <td><b>Emptying the whole crate once</b></td>
      <td>Pick up each of the <code>N</code> fruits exactly once.</td>
      <td><b><code>O(N)</code> Time</b></td>
    </tr>
    <tr>
      <td><b>Buying separate weighing scales</b></td>
      <td>Worst case: all <code>N</code> fruits are different, needing <code>N</code> scales!</td>
      <td><b><code>O(N)</code> Space</b></td>
    </tr>
    <tr>
      <td><b>Sorted Conveyor Belt / Boyer-Moore</b></td>
      <td>Only 1 scale or 1 champion — zero extra table space!</td>
      <td><b><code>O(1)</code> Space</b></td>
    </tr>
  </tbody>
</table>