# 05. HashMap & Frequency Map

> **Status:** 🔄 In Progress | **Solved:** 8

**The Big Idea in One Sentence:** Instead of searching through a messy pile over and over, give every item a labeled cubby so you can find it instantly.

---

## 1. The Everyday Analogy: Speed-Dial Contacts vs. Flipping Through a Notebook

Imagine you write down 500 phone numbers on random pages of a blank notebook. Every time you want to call your friend Maya, you have to flip page by page from page 1 until you spot her name. That is exhausting!

Now imagine you save Maya on Speed Dial. You press one button, and you reach her immediately—whether you have 5 contacts or 5,000 contacts.

A **HashMap** (called a `dict` in Python) is Speed Dial for your data:
- **Key** = The label on the cubby (e.g., `"Maya"`, or the number `7`)
- **Value** = What is inside the cubby (e.g., her phone number, its index, or how many times we saw it)

```mermaid
flowchart LR
  subgraph Slow["❌ Without HashMap (Searching a Messy Pile)"]
    direction LR
    P1["Check item 1"] --> P2["Check item 2"] --> P3["Check item 3"] --> P4["...Check item 500"]
  end
  subgraph Fast["✅ With HashMap (Labeled Speed-Dial Cubbies)"]
    direction LR
    K["Ask for Key: 'apple'"] --> H["Jump straight to Cubby #4"] --> V["Get Value: 3 immediately!"]
  end
```

---

## 2. How It Solves Problems: The "Sticky Note" Trick

Suppose you are given `[2, 7, 11, 15]` and asked: *"Which two numbers add up to 9?"*

Instead of comparing every number with every other number, walk through the list once with a sticky-note pad (your HashMap):

| Step | Current Number | Needed Partner (`9 - num`) | On Sticky Pad (`seen`)? | Action |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `2` (index `0`) | `7` | No (`{}`) | Write `2 -> 0` on sticky pad |
| 2 | `7` (index `1`) | `2` | **Yes!** (`seen[2] = 0`) | Return `[0, 1]` |

You never had to look backward! Your sticky pad remembered everything for you.

---

## 3. The 4 Ways You Will Use This Pattern (Easy → Hard)

```mermaid
flowchart TD
  HM["HashMap / Set Toolbox"]
  HM --> A["1. Duplicate Detector (Set)<br/>'Have I seen this before?'"]
  HM --> B["2. Partner Finder (Dict)<br/>'Where was target - num?'"]
  HM --> C["3. Tally Counter (Counter)<br/>'How many of each item?'"]
  HM --> D["4. Team Buckets (Grouping)<br/>'Put matching items in the same box'"]
```

### Flavor 1: The Bouncer's Guest List (`set`)
A `set` is a HashMap that only stores names, not extra values.
- **Example ([217. Contains Duplicate](./problems/217-contains-duplicate.md)):** Check if `[4, 1, 9, 4]` has duplicates.
- Walk left to right: add `4`, add `1`, add `9`... when you see the second `4`, it is already on the list → return `True`!

### Flavor 2: The Partner Finder (`value → index`)
- **Example ([1. Two Sum](./problems/1-two-sum.md)):** Store `{number: index}` as you walk. Before writing down the current number, check if `target - current` is already written down.

### Flavor 3: The Inventory Tally (`item → count`)
- **Example ([242. Valid Anagram](./problems/242-valid-anagram.md)):** Are `"listen"` and `"silent"` made of the exact same letters?
- Count every letter in both words. If both inventory sheets match, they are anagrams!

### Flavor 4: Sorting Laundry Into Baskets (`group_label → list of items`)
- **Example ([49. Group Anagrams](./problems/49-group-anagrams.md)):** Group `["eat", "tea", "tan", "ate", "nat", "bat"]` into anagram families.
- **The Secret:** If you sort the letters of `"eat"`, `"tea"`, and `"ate"`, they all become `"aet"`. Use `"aet"` as the label on the laundry basket!

```mermaid
flowchart LR
  W1["'eat'"] --> B1["Basket 'aet'<br/>['eat', 'tea', 'ate']"]
  W2["'tea'"] --> B1
  W3["'ate'"] --> B1
  W4["'tan'"] --> B2["Basket 'ant'<br/>['tan', 'nat']"]
  W5["'nat'"] --> B2
  W6["'bat'"] --> B3["Basket 'abt'<br/>['bat']"]
```

---

## 4. Simple Copy-Paste Python Templates

### Template 1: Check for Duplicates (`set`)
```python
def has_duplicate(nums: list[int]) -> bool:
    seen = set()
    for num in nums:
        if num in seen:   # Already on our list?
            return True
        seen.add(num)     # Add to list
    return False
```

### Template 2: Find a Partner (Two Sum Style)
```python
def find_pair(nums: list[int], target: int) -> list[int]:
    seen = {}  # Stores {number: index}
    for i, num in enumerate(nums):
        partner = target - num
        if partner in seen:  # 1. Check BEFORE saving current number
            return [seen[partner], i]
        seen[num] = i        # 2. Save current number & its index
    return []
```

### Template 3: Count Frequencies & Group Items
```python
from collections import Counter, defaultdict

# Count how often each item appears:
counts = Counter(["a", "b", "a"])  # Result: {'a': 2, 'b': 1}

# Group items into baskets:
baskets = defaultdict(list)
for word in ["eat", "tea", "bat"]:
    label = "".join(sorted(word))  # "aet" for both "eat" and "tea"
    baskets[label].append(word)
```

---

## 5. Clue → Pattern Cheat Sheet

| Problem Clue | Pattern / Tool | Why |
| :--- | :--- | :--- |
| "Have I seen this before?" / "Contains duplicate" | `set` | Instant $O(1)$ membership lookup |
| "Find two numbers that sum to target" | `dict` (`value -> index`) | Look up `target - num` in $O(1)$ |
| "Count occurrences" / "Valid anagram" / "Top K frequent" | `Counter` / `dict` | Tally exact frequency of every item |
| "Group matching items together" | `defaultdict(list)` | Bucket items under a shared canonical key |
| "Subarray sum equals K" | Prefix Sum + `dict` | Count earlier prefix sums matching `curr_sum - k` |

---

## 6. Beginner Traps to Avoid

- **Checking AFTER Saving:** In Two Sum, always check `if partner in seen` **before** doing `seen[num] = i`. Otherwise, if `target = 6` and `num = 3`, a number will falsely pair with itself!
- **Using a `list` as a Dictionary Key:** Python forbids lists as dictionary keys because lists can change (`TypeError: unhashable type: 'list'`). Always convert a list to a `tuple` or `str` first!

---

## 7. Your Practice Ladder (Easy → Hard)

Work through the files in `./problems/` in this exact order:

1. [217. Contains Duplicate](./problems/217-contains-duplicate.md) ([Sol](./problems/217-contains-duplicate.py)) — Warm-up with a set
2. [242. Valid Anagram](./problems/242-valid-anagram.md) ([Sol](./problems/242-valid-anagram.py)) — Compare two letter inventories
3. [1. Two Sum](./problems/1-two-sum.md) ([Sol](./problems/1-two-sum.py)) — The classic sticky-note partner lookup
4. [136. Single Number](./problems/136-single-number.md) ([Sol](./problems/136-single-number.py)) — Counting vs. zero-memory tricks
5. [49. Group Anagrams](./problems/49-group-anagrams.md) ([Sol](./problems/49-group-anagrams.py)) — Sorting words into labeled baskets
6. [347. Top K Frequent Elements](./problems/347-top-k-frequent-elements.md) ([Sol](./problems/347-top-k-frequent-elements.py)) — Count frequencies, then bucket by count
7. [128. Longest Consecutive Sequence](./problems/128-longest-consecutive-sequence.md) ([Sol](./problems/128-longest-consecutive-sequence.py)) — Smart set lookup without sorting
8. [560. Subarray Sum Equals K](./problems/560-subarray-sum-equals-k.md) ([Sol](./problems/560-subarray-sum-equals-k.py)) — Combine Prefix Sum + HashMap

---

## 8. Why It's Fast (Time & Space Complexity)

- **Without a HashMap (Brute Force):** For every item, you scan the rest of the list to find a match. If the list has $n$ items, that takes up to $n \times n$ checks $\rightarrow$ $O(n^2)$ time.
- **With a HashMap:** Jumping straight to a labeled cubby takes $O(1)$ (instant) time on average. Doing that once per item across $n$ items takes $O(n)$ time.
- **The Trade-Off (Space):** You have to buy the cabinet of cubbies! Storing up to $n$ items in your map uses $O(n)$ extra memory (space).
