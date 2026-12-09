# 05. HashMap & Frequency Map

> **Think of it like this:** Instead of digging through one giant messy box over and over, sort your stuff into **labeled crates** so you can grab what you need on the **very first try**.

---

## 1. The Story: The Mystery Fruit Crate

Imagine you have **one giant closed crate** filled with 99 oranges and **1 single lime**. You cannot see inside.

Someone tells you: **"Quick, get me a lime!"**

What happens?
* You reach in → pull out an orange 🍊. Nope.
* Reach in again → orange 🍊. Nope.
* Reach in again → orange 🍊. Nope.
* In the **worst case**, you have to pull out **all 99 oranges** before you finally touch that 1 lime at the bottom!

### Now, what is the smarter way?
Use **two labeled crates** instead of one mixed crate:
* Crate 1 has a big sticker: **`🍊 ORANGES`**
* Crate 2 has a big sticker: **`🍋 LIMES`**

Now when someone says **"Get me a lime!"**, you don't search at all. You walk straight to the **`🍋 LIMES`** crate and grab one instantly!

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

**That labeled-crate system is a HashMap!**
*(In Python, a HashMap is called a **dictionary**, written with curly braces `{}`.)*

---

## 2. How Counting Works: The Weighing Scales Analogy

Now suppose you have a mixed crate of **apples 🍎, oranges 🍊, limes 🍋, and mangoes 🥭**, and your boss asks:
**"How many of each fruit (or what is the total weight of each fruit) do we have?"**

Here is what you do:
1. Set up empty **weighing scales** on a table—each with a label:
   * `🍎 Apple Scale`
   * `🍊 Orange Scale`
   * `🍋 Lime Scale`
   * `🥭 Mango Scale`
2. Pull fruits out of the messy crate **one by one**:
   * Pull out an `🍎` → drop it on the **Apple Scale**.
   * Pull out an `🍊` → drop it on the **Orange Scale**.
   * Pull out another `🍎` → drop it on the **Apple Scale** (it goes up!).
   * Keep going until the crate is completely empty.
3. Done! Now if anyone asks **"How much do the limes weigh?"**, you just glance at the **Lime Scale**!

```mermaid
flowchart TD
    Crate["📦 Messy Fruit Crate<br/>🍎 🍊 🍎 🍋 🥭 🍎 🍊"] -->|"Pick 1 fruit at a time<br/>(Empty crate ONCE!)"| Sort{"What fruit<br/>is in my hand?"}
    Sort -->|"🍎"| S1["⚖️ Apple Scale<br/><b>Count: 3</b>"]
    Sort -->|"🍊"| S2["⚖️ Orange Scale<br/><b>Count: 2</b>"]
    Sort -->|"🍋"| S3["⚖️ Lime Scale<br/><b>Count: 1</b>"]
    Sort -->|"🥭"| S4["⚖️ Mango Scale<br/><b>Count: 1</b>"]
```

You only touched every fruit **once**, and now you know every single answer immediately!

---

## 3. Let's Solve 3 Real Problems Together (Interactive!)

Click each step below to watch the labeled crates solve real interview problems.

### Problem 1 (Easy): Find the Most Frequent Number
**Question:** Given `[4, 2, 4, 9, 4, 2]`, which number appears the most times?

**How to think about it:** Literally the **weighing scales**! Put each number on its own labeled scale, then look for the heaviest scale.

<table>
  <thead>
    <tr>
      <th>Number Pulled</th>
      <th>⚖️ Scale <code>4</code></th>
      <th>⚖️ Scale <code>2</code></th>
      <th>⚖️ Scale <code>9</code></th>
      <th>Heaviest So Far</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>4</code></td>
      <td><b>1</b></td>
      <td>0</td>
      <td>0</td>
      <td><code>4</code> (1)</td>
    </tr>
    <tr>
      <td><code>2</code></td>
      <td>1</td>
      <td><b>1</b></td>
      <td>0</td>
      <td><code>4</code> (1)</td>
    </tr>
    <tr>
      <td><code>4</code></td>
      <td><b>2</b></td>
      <td>1</td>
      <td>0</td>
      <td><code>4</code> (2)</td>
    </tr>
    <tr>
      <td><code>9</code></td>
      <td>2</td>
      <td>1</td>
      <td><b>1</b></td>
      <td><code>4</code> (2)</td>
    </tr>
    <tr>
      <td><code>4</code></td>
      <td><b>3</b></td>
      <td>1</td>
      <td>1</td>
      <td><b><code>4</code> (3) 🏆</b></td>
    </tr>
    <tr>
      <td><code>2</code></td>
      <td>3</td>
      <td><b>2</b></td>
      <td>1</td>
      <td><b><code>4</code> (3) 🏆</b></td>
    </tr>
  </tbody>
</table>

---

### Problem 2 (Classic): Two Sum — The "Missing Puzzle Piece" Trick
**Question:** Given `[2, 7, 11, 15]` and a target of **`9`**, find the positions of two numbers that add up to `9`.

**The Secret Idea:**
Imagine you want two puzzle pieces that add up to **`9`**.
Every time you pick up a piece from the crate, ask **one simple question**:
> **"What missing piece do I need to reach 9? (`missing = 9 - current`) Have I already put that missing piece on my table?"**

* If **YES** → Grab it! You win! 🎉
* If **NO** → Place your current piece on its labeled spot on the table (with a sticky note showing its index) and move to the next piece!

<details>
  <summary><b>👆 Click here to step through [2, 7, 11, 15] for Target = 9</b></summary>
  <br/>
  <table>
    <thead>
      <tr>
        <th>Step</th>
        <th>Piece in Hand</th>
        <th>Missing Piece Needed (<code>9 - piece</code>)</th>
        <th>Is Missing Piece on My Table?</th>
        <th>What I Do</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b>1</b></td>
        <td><code>2</code> (spot 0)</td>
        <td><code>9 - 2 = 7</code></td>
        <td>❌ No (Table is empty)</td>
        <td>Put <code>2 → spot 0</code> on my labeled table</td>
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

Notice you **never** had to go back and re-check old numbers! Your labeled table remembered them for you.

---

### Problem 3 (Medium): Group Anagrams — Matching Laundry Baskets
**Question:** Group words made of the exact same letters: `["eat", "tea", "tan", "ate", "nat", "bat"]`.

**The Secret Idea:**
If you put the letters of `"eat"`, `"tea"`, and `"ate"` in alphabetical order, **all three spell `"aet"`**!
So `"aet"` becomes the **sticker on the crate**!

```mermaid
flowchart LR
    W1["'eat' → sort → 'aet'"] --> B1["📦 Crate 'aet'<br/>['eat', 'tea', 'ate']"]
    W2["'tea' → sort → 'aet'"] --> B1
    W3["'ate' → sort → 'aet'"] --> B1
    W4["'tan' → sort → 'ant'"] --> B2["📦 Crate 'ant'<br/>['tan', 'nat']"]
    W5["'nat' → sort → 'ant'"] --> B2
    W6["'bat' → sort → 'abt'"] --> B3["📦 Crate 'abt'<br/>['bat']"]
```

---

## 4. WAIT! When Do You NOT Need a HashMap? (The Conveyor Belt Rule)

This is what separates beginners from pros! **Do NOT blindly throw a HashMap at every problem.** Look at the constraints first!

### The Sorted Conveyor Belt Story
Remember our fruit weighing example? We needed **4 separate weighing scales** because the crate was **messy and mixed up** (`🍎 🍊 🍎 🍋 🍎`).

Now imagine a neat factory **conveyor belt** where the boss promises:
> **"The items are SORTED! All apples will come first, then all oranges, then all limes!"**

```mermaid
flowchart LR
    Belt["🏭 Sorted Conveyor Belt:<br/>🍎 🍎 🍎  ➡️  🍊 🍊  ➡️  🍋 🍋 🍋 🍋"] -->|"Only ONE scale needed!"| OneScale["⚖️ Single Reusable Scale<br/>1. Weigh all 🍎 → Print 3 → Reset to 0!<br/>2. Weigh all 🍊 → Print 2 → Reset to 0!<br/>3. Weigh all 🍋 → Print 4 → Done!"]
```

Look what just happened!
Because the belt is **ordered**, once the first `🍊` shows up, you know **you will NEVER see another `🍎` again!**
So you only need **ONE single scale** instead of buying a table full of scales!

### Quick Decision Guide: HashMap or Not?

```mermaid
flowchart TD
    Start{"What does the input look like?"}
    Start -->|"Messy / Unsorted<br/>(Random order)"| NeedHM["✅ USE A HASHMAP!<br/>(Labeled crates give instant lookup)"]
    Start -->|"Already Sorted<br/>(Ascending / Descending)"| NoHM["🛑 Probably DON'T need a HashMap!<br/>Use a single counter, Two Pointers,<br/>or Binary Search to save space!"]
```

<details>
  <summary><b>🧠 Mini Quiz: Should you use a HashMap here? (Click to test yourself!)</b></summary>
  <br/>
  <table>
    <thead>
      <tr>
        <th>Situation</th>
        <th>Use HashMap?</th>
        <th>Why?</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b>Unsorted</b> array, find two numbers that add to <code>9</code> (need original indices)</td>
        <td>✅ <b>YES</b></td>
        <td>Data is messy and you can't sort it (sorting ruins original indices).</td>
      </tr>
      <tr>
        <td><b>Sorted</b> array, find two numbers that add to <code>9</code></td>
        <td>❌ <b>NO</b></td>
        <td>Use <b>Two Pointers</b> (left & right hands) — uses ZERO extra crates!</td>
      </tr>
      <tr>
        <td><b>Sorted</b> array, remove duplicates</td>
        <td>❌ <b>NO</b></td>
        <td>Duplicates are sitting right next to each other (like the conveyor belt)! Just compare with the previous item.</td>
      </tr>
      <tr>
        <td><b>Unsorted</b> list of words, count how often each word appears</td>
        <td>✅ <b>YES</b></td>
        <td>Words arrive in random order, so you need a weighing scale per unique word.</td>
      </tr>
    </tbody>
  </table>
</details>

---

## 5. Simple Python Code (Just Like the Story)

### Pattern A: Weighing Scales (Count Frequencies)
```python
def most_frequent(nums: list[int]) -> int:
    scales = {}  # Our empty table of weighing scales (dictionary)

    # Empty the crate ONE item at a time
    for num in nums:
        # Put 'num' on its labeled scale (start at 0 if it's a brand-new scale)
        scales[num] = scales.get(num, 0) + 1

    # Return the label of the heaviest scale
    return max(scales, key=scales.get)
```

### Pattern B: Missing Puzzle Piece (`Two Sum`)
```python
def two_sum(nums: list[int], target: int) -> list[int]:
    table = {}  # Stores {number: its_index}

    for i, num in enumerate(nums):
        missing = target - num          # What piece do I need?
        if missing in table:            # Is it already in its labeled crate?
            return [table[missing], i]  # Found both!
        table[num] = i                  # Otherwise, put current piece on table

    return []
```

### Pattern C: Matching Laundry Baskets (`Group Anagrams`)
```python
from collections import defaultdict

def group_anagrams(words: list[str]) -> list[list[str]]:
    crates = defaultdict(list)  # Auto-creates an empty crate for any new label

    for word in words:
        label = "".join(sorted(word))  # "eat" -> "aet"
        crates[label].append(word)     # Drop word into crate "aet"

    return list(crates.values())
```

---

## 6. Your Practice Ladder (Easy → Hard)

1. [217. Contains Duplicate](./problems/217-contains-duplicate.md) — *Put items in a crate; stop if an item already has a twin inside*
2. [242. Valid Anagram](./problems/242-valid-anagram.md) — *Weigh the letters of both words and check if the scales match*
3. [1. Two Sum](./problems/1-two-sum.md) — *The Missing Puzzle Piece trick*
4. [136. Single Number](./problems/136-single-number.md) — *Compare HashMap scales vs. zero-space trick*
5. [49. Group Anagrams](./problems/49-group-anagrams.md) — *Sorted-letter laundry crates*
6. [347. Top K Frequent Elements](./problems/347-top-k-frequent-elements.md) — *Find the top K heaviest scales*
7. [128. Longest Consecutive Sequence](./problems/128-longest-consecutive-sequence.md) — *Put everything in labeled crates so you can check `num + 1` instantly*
8. [560. Subarray Sum Equals K](./problems/560-subarray-sum-equals-k.md) — *Missing piece trick combined with running totals*

---

## 7. Time & Space Explained Simply (The Big Trade-Off!)

Now let's put the official Big-O names onto our **Fruit Crate & Weighing Scales** story:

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
      <td>You walk straight to the <code>🍋 LIMES</code> crate — 1 grab, no searching!</td>
      <td><b><code>O(1)</code></b> (Instant!)</td>
    </tr>
    <tr>
      <td><b>Emptying the whole crate once</b></td>
      <td>If there are <code>N</code> fruits in the crate, you pick up each fruit <b>exactly once</b> (<code>N</code> steps total).</td>
      <td><b><code>O(N)</code> Time</b></td>
    </tr>
    <tr>
      <td><b>Buying separate weighing scales</b></td>
      <td>In the worst case, all <code>N</code> fruits are different kinds, so you need <b><code>N</code> separate scales</b> on your table!</td>
      <td><b><code>O(N)</code> Space</b></td>
    </tr>
    <tr>
      <td><b>Sorted Conveyor Belt (no HashMap)</b></td>
      <td>You only need <b>1 single scale</b> for the whole job!</td>
      <td><b><code>O(1)</code> Space</b></td>
    </tr>
  </tbody>
</table>

> **The Golden Trade-Off of a HashMap:**
> A HashMap is **super fast (`O(N)` time instead of searching again and again in `O(N²)`)**, **BUT** it costs you **extra table space (`O(N)` space)** for all those crates and scales!