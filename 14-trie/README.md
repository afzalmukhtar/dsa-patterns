# 14. Trie (Prefix Tree)

> **Think of it like this:** Instead of writing `"CAT"`, `"CAR"`, `"CARD"`, and `"CARE"` on 4 separate index cards (repeating `C-A` over and over!), build a **branching hallways maze** where every word shares the same starting letter doors!

*(Fun fact: "Trie" comes from the middle of the word re**TRIE**val — most people pronounce it **"try"** so it doesn't sound like "tree"!)*

---

## 1. Story 1: Your Phone Keyboard's Autocomplete Maze

Imagine you type **`"ca"`** into your phone search bar, and instantly it suggests **`"cat"`, `"car"`, `"card"`, `"care"`**.
How does your phone NOT scan through all 100,000 English words every single time you tap one letter?

### The Shared Letter Hallways (Trie!)
Start at an empty **Front Lobby (`Root`)**. Every room has labeled doors (`a` through `z`) leading to the next letter.
Whenever a room marks the **end of a complete word**, stick a **⭐ Gold Star (`is_end = True`)** on the wall!

```mermaid
flowchart TD
    Root["🚪 Lobby (Root)"] --> C["'c'"]
    C --> A["'a'"]
    A --> T["'t' ⭐<br/><b>('cat')</b>"]
    A --> R["'r' ⭐<br/><b>('car')</b>"]
    R --> D["'d' ⭐<br/><b>('card')</b>"]
    R --> E["'e' ⭐<br/><b>('care')</b>"]
```

### Watch How Crazy Fast Everything Becomes!
1. **Does `"car"` exist?** Walk `Lobby → c → a → r`. Does room `'r'` have a **⭐ Gold Star**? **YES!** (`3` tiny steps — didn't matter if the dictionary had 10 million other words!)
2. **Does `"ca"` exist as a FULL word?** Walk `Lobby → c → a`. Does room `'a'` have a **⭐ Gold Star**? **❌ NO!** So `"ca"` is NOT a full word!
3. **Does ANY word START WITH `"ca"` (`startsWith("ca")`)?** Walk `Lobby → c → a`. Did we hit a locked wall? **NO!** So **YES**, words starting with `"ca"` exist (and EVERY word below room `'a'` is an instant autocomplete suggestion)!

> ⚠️ **Top Beginner Bug:** Forgetting the **⭐ Gold Star (`is_end`)**! Without it, `"ca"` would falsely look like a valid word just because `"cat"` walked through rooms `c` and `a`!

---

## 2. Story 2: Wildcard Detective & Boggle Super-Speed!

### Wildcard Search (`211. Design Add and Search Words`)
What if someone searches for **`"c.t"`**, where **`.`** means *"any letter door works"*?
* Walk through door `'c'`.
* Hit `.` → **Clone yourself** and peek through **EVERY open door** in that room (`'a'`, `'o'`, `'u'`, ...) to see if any branch leads to `'t' ⭐`!

### Word Search II (`212` — Hard Boss: Trie + Grid DFS!)
Suppose you have a 4×4 Boggle letter board and a list of **30,000 target words** to find!
* **Slow Way:** Search the entire grid 30,000 separate times. ❌
* **Trie Magic:** Put all 30,000 words into **ONE Trie**. Walk the Boggle grid **ONCE**! The instant your path spells `"qx"` — and room `'q'` has **NO door `'x'`** in the Trie — **STOP IMMEDIATELY (PRUNE!)** instead of wasting time exploring dead ends!

<details>
  <summary><b>👆 Click here to trace Insert("app"), Search("app"), Search("ap"), StartsWith("ap")</b></summary>
  <br/>
  <table>
    <thead>
      <tr>
        <th>Operation</th>
        <th>Path Walked</th>
        <th>Room Check</th>
        <th>Result</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><code>insert("apple")</code></td>
        <td><code>Root → a → p → p → l → e ⭐</code></td>
        <td>Create missing doors; put ⭐ on <code>e</code></td>
        <td>Stored!</td>
      </tr>
      <tr>
        <td><code>search("app")</code></td>
        <td><code>Root → a → p → p</code></td>
        <td>Path exists, but NO ⭐ on 2nd <code>p</code>!</td>
        <td><b><code>False</code></b></td>
      </tr>
      <tr>
        <td><code>startsWith("app")</code></td>
        <td><code>Root → a → p → p</code></td>
        <td>Path exists! (Don't need ⭐!)</td>
        <td><b><code>True</code></b></td>
      </tr>
      <tr>
        <td><code>insert("app")</code></td>
        <td><code>Root → a → p → p ⭐</code></td>
        <td>Reuses existing rooms! Adds ⭐ on 2nd <code>p</code>!</td>
        <td>Stored!</td>
      </tr>
      <tr>
        <td><code>search("app")</code></td>
        <td><code>Root → a → p → p ⭐</code></td>
        <td>Path exists AND has ⭐!</td>
        <td><b><code>True</code> 🏆</b></td>
      </tr>
    </tbody>
  </table>
</details>

---

## 3. WAIT! Trie vs. HashSet — When Do You NOT Need a Trie? (Constraint Lock-In)

```mermaid
flowchart TD
    Q{"Do you need PREFIX queries (startsWith, autocomplete,<br/>wildcards like 'c.t', or pruning a word grid)?"}
    Q -->|"YES!"| YesT["✅ USE A TRIE!<br/>(HashSet would have to scan EVERY word in the dictionary!)"]
    Q -->|"NO (Only checking exact full-word matches)"| NoT["🛑 DON'T BUILD A TRIE!<br/>A plain Python <code>set()</code> is 1 line of code,<br/>uses less memory, and is faster in practice!"]
```

---

## 4. Simple Python Code (Just Like the Story)

### Pattern A: Clean Trie Blueprint (`208. Implement Trie`)
```python
class TrieNode:
    def __init__(self):
        self.doors = {}      # 'a' -> TrieNode (labeled doors!)
        self.is_end = False  # ⭐ Gold Star!

class Trie:
    def __init__(self):
        self.lobby = TrieNode()

    def insert(self, word: str) -> None:
        room = self.lobby
        for ch in word:
            if ch not in room.doors:
                room.doors[ch] = TrieNode()
            room = room.doors[ch]
        room.is_end = True   # Stick ⭐ Gold Star on the wall!

    def search(self, word: str) -> bool:
        room = self._walk(word)
        return room is not None and room.is_end

    def startsWith(self, prefix: str) -> bool:
        return self._walk(prefix) is not None

    def _walk(self, text: str):
        room = self.lobby
        for ch in text:
            if ch not in room.doors:
                return None
            room = room.doors[ch]
        return room
```

---

## 5. Your Practice Ladder (Easy → Hard)

1. **208. Implement Trie (Prefix Tree)** (Medium) — *The pure blueprint above — memorize this!*
2. **14. Longest Common Prefix** (Easy) — *Walk straight down until a room has 2 doors or a ⭐!*
3. **211. Design Add and Search Words Data Structure** (Medium) — *Wildcard `.` cloning DFS*
4. **648. Replace Words** (Medium) — *Stop at the VERY FIRST ⭐ Gold Star you hit!*
5. **1268. Search Suggestions System** (Medium) — *Real Amazon search-bar autocomplete*
6. **212. Word Search II** (Hard) — *Boggle grid DFS supercharged with Trie pruning!*

---

## 6. Time & Space Explained Simply

Let **$L$** be the length of the word you are typing (e.g., `"apple"` has $L = 5$):

<table>
  <thead>
    <tr>
      <th>Operation</th>
      <th>What It Means in Our Maze Story</th>
      <th>Big-O Name</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>Insert / Search / StartsWith</b></td>
      <td>You ONLY walk through <code>L</code> letter doors — completely independent of whether there are 10 words or 10 MILLION words in the Trie!</td>
      <td><b><code>O(L)</code> Time</b></td>
    </tr>
    <tr>
      <td><b>Memory for the Maze</b></td>
      <td>At most one room per character across all stored words (and shared prefixes save lots of rooms!).</td>
      <td><b><code>O(Total Characters)</code> Space</b></td>
    </tr>
  </tbody>
</table>